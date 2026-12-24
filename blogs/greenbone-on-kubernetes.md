---
title: "Deploying Greenbone OpenVAS on Kubernetes: Vulnerability Scanning for a Home Lab That Actually Works"
date: "2026-12-23"
category: "Security"
tags: ["Greenbone", "OpenVAS", "Kubernetes", "Security", "DevSecOps", "Homelab", "Vulnerability Scanning"]
excerpt: "How I deployed Greenbone Community Edition on a 6-node RKE2 cluster, scanned every host and service in the lab, and the bugs I had to fight through to get there — including a postgres OOM kill and a silent alive-detection bug."
author: "Roshan Nagekar"
---

## 1. The Question Nobody Asks Until It's Too Late

After setting up Wazuh for log-based detection and FIM, I had a gap: I knew what was happening on my hosts *after* something ran. I didn't know what the attack surface actually looked like from the network. What ports are open that shouldn't be? Which services have known CVEs? What would an attacker see before they even touched the filesystem?

That's what a vulnerability scanner answers. And the gold standard for open-source vulnerability scanning is Greenbone/OpenVAS — the same engine used by commercial products like Tenable and Qualys at their core. I wanted to run the real thing, not a wrapper.

This post is a walkthrough of deploying Greenbone Community Edition on the same 6-node RKE2 cluster I use for everything else, scanning the full lab infrastructure, and fixing the three bugs I ran into before the first real scan completed.

---

## 2. What is Greenbone / OpenVAS?

Greenbone Community Edition is the open-source distribution of the Greenbone Vulnerability Management stack. Despite the name changes over the years (OpenVAS → GVM → Greenbone CE), the components have stayed consistent:

| Component | Role |
|-----------|------|
| **openvasd** | The actual scanner — forks `openvas` per scan, runs NVT plugins against targets |
| **gvmd** | Scan manager — stores targets, tasks, credentials, results; talks to openvasd over HTTP |
| **GSA** | Web UI — the dashboard you interact with |
| **Feed service** | Syncs the NVT plugin library (~95k VTs + 103k Notus advisories) from Greenbone's servers |

The NVT library (Network Vulnerability Tests) is what makes the scanner useful. These are NASL scripts that test for specific CVEs, misconfigs, and service weaknesses. When you run a scan, openvasd forks a fresh `openvas` process per target host, loads the relevant NVTs, and runs them.

The "Full and Fast" scan config runs all ~198k checks. It takes hours for a single host. That's not a bug — that's the depth you're getting.

![Greenbone GSA dashboard showing 5 total reports, 40 findings, severity distribution chart, and top hosts by findings count](/images/blog-images/greenbone-on-kubernetes/01.png)
*The GSA dashboard after all scans completed — 5 reports, 40 total findings, average severity 4.8. The top hosts bar chart immediately tells you which targets had the most issues.*

---

## 3. Why Run It on Kubernetes?

Same reason as Wazuh: I wanted to run real production-grade tools in my actual cluster, not a Docker Compose setup on a spare laptop. Kubernetes gives me persistent storage via Longhorn, resource limits so the scanner doesn't starve other workloads, and the same deployment pattern I use for everything else.

There's a community Helm chart (`gvm-lite-stack` by ozgen) that packages all the Greenbone components for Kubernetes. It's not the official Greenbone chart, but it's the only Kubernetes-native packaging that works with the current version.

The cluster: 3 masters (RKE2, Ubuntu) + 3 workers, Longhorn storage, MetalLB, nginx-ingress on master1, all traffic over WireGuard VPN.

---

## 4. The Stack: gvm-lite-stack v0.30.0

The Helm chart deploys six pods:

```
openvas-service   — openvasd HTTP API + scanner binary
gvmd-lite         — scan management API
gsa-lite          — web UI (nginx serving React)
gvmr-lite         — report generation
feed-service      — NVT feed sync (runs continuously)
greenbone-postgresql-0 — postgres 15 for gvmd state
```

The PVCs are the key sizing decisions:

| PVC | Purpose | Size |
|-----|---------|------|
| gvm-plugins-pvc | NVT plugin store | 10Gi |
| gvm-notus-pvc | Notus advisories | 5Gi |
| gvm-log-pvc | Scanner logs | 1Gi |
| gvm-gvm-pvc | gvmd state | 2Gi |
| postgresql PVC | Scan results, VT metadata | 30Gi |

The postgresql PVC is bigger than it looks necessary — the VT metadata sync loads 198k entries into postgres under heavy query load during scans.

My `values.yaml`:

```yaml
namespace: greenbone

feed:
  tz: "Asia/Kolkata"
  pvc:
    plugins: {name: gvm-plugins-pvc, size: 10Gi}
    notus:   {name: gvm-notus-pvc,   size: 5Gi}
    logs:    {name: gvm-log-pvc,     size: 1Gi}
    gvm:     {name: gvm-gvm-pvc,     size: 2Gi}

postgresql:
  enabled: true
  primary:
    persistence:
      enabled: true
      size: 30Gi
      storageClass: longhorn
    resources:
      requests:
        cpu: "250m"
        memory: "512Mi"
      limits:
        cpu: "1"
        memory: "1Gi"
  auth:
    username: "gvmd"
    password: "your-db-password"
    database: "gvmd-lite-service"

gvmdLite:
  resources:
    requests:
      cpu: "500m"
      memory: "1Gi"
    limits:
      cpu: "2"
      memory: "4Gi"
  secrets:
    ADMIN_PASSWORD: "your-admin-password"
    JWT_SECRET: "your-jwt-secret"
    CREDENTIAL_ENCRYPTION_KEY: "your-base64-encryption-key"
```

Deploy:
```bash
kubectl create namespace greenbone
helm upgrade --install greenbone ./gvm-lite-stack \
  -n greenbone -f values.yaml
```

---

## 5. Bug #1: Postgres OOM Kill

The first scan I tried to start immediately failed with "A database error occurred." No useful detail in the UI.

Checking the postgres pod:

```bash
kubectl describe pod -n greenbone greenbone-postgresql-0
```

```
Last State: Terminated
  Reason: OOMKilled
  Exit Code: 137
```

The default postgres resource limit in the chart was 192Mi. The VT metadata sync (198k NVT entries written to postgres) pushed it over. During a scan, gvmd also queries the VT table heavily to build the scan config, which hit the same limit repeatedly.

Fix — add proper resource limits to `values.yaml`:

```yaml
postgresql:
  primary:
    resources:
      requests:
        memory: "512Mi"
      limits:
        memory: "1Gi"
```

Then `helm upgrade` to apply. Postgres stayed healthy after that. If you're running a large environment with frequent scans, consider going higher — 2Gi limit is safer.

---

## 6. Bug #2: The Login Field Names

After deployment, the admin login with the password from `values.yaml` didn't work. Standard "wrong credentials" response.

The API endpoint is `/auth/login`. I tried the obvious field names (`UsernameOrEmail`, `username`, `email`) — all returned 401. The chart readme didn't document the request schema.

Found it by extracting struct tags from the gvmd binary:

```bash
kubectl exec -n greenbone deploy/gvmd-lite -- sh -c \
  "strings /api | grep -E 'username|password' | head -20"
```

The JSON tags are `username_email` and `password` (lowercase). The working login:

```bash
curl -s -X POST http://gvmd-lite.greenbone.svc.cluster.local:8082/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username_email":"admin","password":"your-admin-password"}'
```

Returns a JWT you pass as `Authorization: Bearer <token>` for all subsequent API calls.

---

## 7. Bug #3: The Credential Schema

I wanted SSH credential scanning so openvas could do authenticated checks — kernel versions, installed packages, local misconfigs that don't have a network-visible service. The endpoint is `/api/v1/credentials`.

First attempt used a flat schema:

```json
{
  "name": "v4c-ssh-root",
  "service": "usk",
  "username": "root",
  "private_key": "-----BEGIN OPENSSH PRIVATE KEY-----..."
}
```

400 response. After pulling the swagger spec embedded in the binary, the correct schema nests credential fields under the service type key:

```json
{
  "name": "v4c-ssh-root",
  "service": "usk",
  "usk": {
    "username": "root",
    "private_key": "-----BEGIN OPENSSH PRIVATE KEY-----..."
  }
}
```

Same pattern for other types: `up` for username/password, `snmp` for SNMP. The service name is the key under which the credential object is nested.

---

## 8. Setting Up Targets and Tasks via API

With auth and credentials working, I set up all targets and tasks programmatically. Five scan targets:

| Target | Hosts | Credential |
|--------|-------|-----------|
| v4c-nodes-all | 6 cluster nodes + gateway | SSH key (root) |
| v4c-ingress | ingress node | SSH key (root) |
| wordpress-site-1 | External hostname | — |
| wordpress-site-2 | External hostname | — |
| wordpress-site-3 | External hostname | — |

All targets use `alive_test_id: 3` (consider alive) — skip the alive-detection phase and scan all hosts unconditionally. Right choice for internal infrastructure where you know the hosts are up.

```bash
curl -s -X POST http://$GVMD/api/v1/targets \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "v4c-nodes-all",
    "hosts": "192.168.x.x,192.168.x.x,192.168.x.x,10.x.x.x",
    "alive_test_id": 3,
    "ssh_credential_id": "'$CRED_ID'"
  }'
```

Task creation:
```bash
curl -s -X POST http://$GVMD/api/v1/tasks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "v4c Infrastructure - Full Scan",
    "target_id": "'$TARGET_ID'",
    "scan_config_id": "full_and_fast"
  }'
```

Start a scan — note the path is `task-execution` (singular), not `tasks/{id}/start`:
```bash
curl -s -X POST \
  http://$GVMD/api/v1/task-execution/$TASK_ID/start \
  -H "Authorization: Bearer $TOKEN"
```

![GSA Tasks page showing all 5 scan tasks — 3 WordPress sites, v4c Infrastructure Full Scan, and v4c Ingress Web App Scan — with their target assignments](/images/blog-images/greenbone-on-kubernetes/05.png)
*Five tasks configured via API. The infrastructure and ingress tasks have the SSH credential attached via their targets.*

![GSA Targets page showing v4c-nodes-all and v4c-ingress with SSH Key credential and Consider Alive test strategy](/images/blog-images/greenbone-on-kubernetes/06.png)
*Targets with the SSH credential attached. "Consider Alive" means openvas skips the alive detection phase and scans all listed hosts directly — important for internal infra.*

---

## 9. The Alive Detection Bug (Silent 0% Forever)

The first infrastructure scan stayed at 0% for three days. Not an error — just 0%, status "running."

The root cause: gvm-lite v0.30.0 has a bug where it sends `test_alive_hosts_only: 1` to openvasd but `alive_test_methods: []` (empty array). OpenVAS interprets this as "run alive tests but use no methods" — so it never marks any host as alive and never starts scanning. It just waits indefinitely.

The fix: use LAN IPs instead of WireGuard IPs for the target. The openvas pod runs on the cluster network and can reach the LAN directly. With LAN IPs, the internal ICMP check succeeds, hosts get marked alive, and scanning begins.

You can verify the scan is actually running by checking the openvas process table directly:

```bash
kubectl exec -n greenbone deploy/openvas-service -- sh -c \
  "ls /proc/ | while read pid; do
    cmdline=\$(cat /proc/\$pid/cmdline 2>/dev/null | tr '\0' ' ')
    echo \$cmdline
  done" | grep "openvas: testing" | sort -u
```

If you see host IPs listed with NVT names next to them, the scan is running regardless of what the UI shows.

---

## 10. The Progress Display

Even with scans genuinely running, the UI showed 0% for multi-host scans while single-host scans showed real progress.

The reason: gvmd calculates progress as an average across all hosts. With 7 hosts each running 198k VTs, the nmap/port discovery phase has to complete on each host before results start flowing back through openvasd's HTTP layer. Until that happens, the DB progress column stays 0 and the UI reflects that.

It's a cosmetic limitation of this gvm-lite version, not a scan failure. The IT-Grundschutz compliance scan (72 VTs) showed progress much sooner because it has far fewer checks per host.

![GSA Task Executions page showing v4c Ingress Web App Scan and v4c Infrastructure Full Scan both at 100% FINISHED](/images/blog-images/greenbone-on-kubernetes/02.png)
*Both infrastructure scans finished — the ingress scan in about an hour, the full 7-host scan overnight. The execution IDs match the postgres records I was watching during the debug.*

---

## 11. What the Scans Found

### Infrastructure Scan — 27 Findings

The full infrastructure scan found 27 issues across the cluster nodes and gateway.

![Infrastructure scan report showing 27 findings — SSL/TLS Untrusted CA detections at medium severity, Weak MAC Algorithm on SSH, and TCP Timestamps Information Disclosure](/images/blog-images/greenbone-on-kubernetes/17.png)
*The infra scan findings list. The SSL/TLS items dominate — these are the kube-system internal services using self-signed certs, which is expected but worth knowing about. The SSH item is the actionable one.*

The findings break down into three categories:

**SSL/TLS Known Untrusted / Dangerous CA (Medium, 5.0):** These are the Kubernetes internal services — kube-apiserver, etcd, kubelet — using the cluster's self-signed CA. The scanner doesn't trust it because it's not in the public CA store. This is expected in any self-managed cluster, but it means any tool that checks cert trust will flag these. Worth noting, not urgent to fix unless you're doing mTLS validation.

Clicking into the finding shows the full cert chain detail:

![Finding detail for SSL/TLS Untrusted CA — showing the cert issued by the kube-ingress controller, fingerprint, validity dates, and the solution to replace with a CA-signed certificate](/images/blog-images/greenbone-on-kubernetes/18.png)
*The scanner pulled the actual certificate, showed the full chain, identified the issuer as the internal Kubernetes CA, and flagged validity. The solution recommendation is correct — in production you'd replace these with certs from a trusted CA like Let's Encrypt. For a homelab, the finding is informational.*

**Weak MAC Algorithm Supported (SSH) (Medium, 2.6):** Several nodes were still accepting weak SSH MAC algorithms (`hmac-md5`, `hmac-sha1-96`, `umac-64`). The fix is straightforward — add a `MACs` line to `/etc/ssh/sshd_config` on each node restricting to modern algorithms only. This was a genuine misconfiguration I hadn't touched since initial cluster setup.

**TCP Timestamps Information Disclosure (Low, 2.6):** The TCP timestamp option is enabled on all nodes, which can allow remote uptime estimation. Low severity, easy to disable via sysctl (`net.ipv4.tcp_timestamps=0`), but not urgent.

### Assets — Auto-Discovered

One thing that works well out of the box: after scans complete, Greenbone automatically builds an asset inventory from everything it found. 15 assets were auto-discovered and marked as managed.

![GSA Assets page showing 15 managed assets auto-discovered from scan results, including Kubernetes internal services and external hostnames](/images/blog-images/greenbone-on-kubernetes/04.png)
*The asset inventory built automatically from scan results. Kubernetes internal service hostnames showed up here because the scanner followed the cert SANs during TLS inspection. Useful for inventory even if you weren't tracking these explicitly.*

### WordPress Scans — 4 Findings, One Critical

The three WordPress sites completed in 20–30 minutes each. One finding stood out immediately.

![WordPress scan report showing CRITICAL 8.8 severity for WordPress WP Reset PRO Plugin vulnerabilities and Low 2.6 TCP Timestamps](/images/blog-images/greenbone-on-kubernetes/19.png)
*WordPress scan results — a CVSS 8.8 critical on the WP Reset PRO plugin. The plugin was installed on two hosts (hence two entries for the same finding). TCP Timestamps is the same low-severity item from the infra scan.*

**WordPress WP Reset PRO Plugin <= 5.98 (Critical, CVSS 8.8):** This is a real vulnerability — two CVEs, both serious:

![Finding detail for WP Reset PRO Plugin showing CVE-2021-36908 (CSRF to database reset) and CVE-2021-36909 (authenticated database wipe), with references to patchstack](/images/blog-images/greenbone-on-kubernetes/20.png)
*Two CVEs in one finding. CVE-2021-36908 allows CSRF to trigger a full database reset — no authentication needed, just get an admin to click a link. CVE-2021-36909 allows any authenticated user to wipe the entire database regardless of their role. The fix is straightforward: update to 5.99 or later.*

The plugin was installed at version 3.04 — well below the fixed version 5.99. This would have been sitting there indefinitely without a scanner. The fix was a one-click plugin update.

This is the value of running a vulnerability scanner rather than relying on manual patching: plugins get installed, forgotten, and drift. The scanner doesn't forget.

---

## 12. Compliance Scans

Greenbone includes compliance scan configs — policy-based assessments that check whether a host meets a specific security standard. The community edition ships with 7 configs, mostly Huawei/EulerOS focused, with one general-purpose option: IT-Grundschutz Kompendium (German BSI standard).

![GSA Compliance Configs page showing all 7 available policies including EulerOS variants, GaussDB, Huawei Datacom, and IT-Grundschutz Kompendium](/images/blog-images/greenbone-on-kubernetes/10.png)
*All 7 available compliance configs. IT-Grundschutz is the most general — the others target specific Huawei/EulerOS environments. The checks themselves (logging, password policy, service exposure, file permissions) are sensible baselines regardless of the named standard.*

I created three compliance tasks — IT-Grundschutz against both the nodes and the ingress, plus EulerOS Security Config against the nodes:

![GSA Compliance Tasks page showing 3 tasks — v4c Nodes IT-Grundschutz, v4c Nodes EulerOS Security Config, and v4c Ingress IT-Grundschutz — all targeting v4c-nodes-all or v4c-ingress](/images/blog-images/greenbone-on-kubernetes/09.png)
*Three compliance tasks configured. Compliance tasks use the same target+scanner pattern as regular scan tasks, just pointing to a policy instead of a scan config.*

Compliance task creation via API:
```bash
curl -s -X POST http://$GVMD/api/v1/tasks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "v4c Nodes - IT-Grundschutz Compliance",
    "target_id": "'$TARGET_ID'",
    "policy_id": "'$POLICY_ID'"
  }'
```

All three finished. The results were sobering in a useful way:

![GSA Compliance Reports page showing all 3 compliance scans done — EulerOS at 3.3% compliance, IT-Grundschutz reports at 0.0% compliance](/images/blog-images/greenbone-on-kubernetes/08.png)
*0% and 3.3% compliance scores. These are lab nodes that were never hardened to any standard — they're configured for functionality, not compliance. The EulerOS config scored slightly higher (3.3%) despite the nodes not running EulerOS, because a handful of generic checks happened to pass.*

0% IT-Grundschutz compliance on a lab that runs production-grade tools is not a surprise — these nodes were provisioned for functionality, not for passing a security audit. But the report gives you a prioritised list of exactly what to fix, which is the actual value.

![GSA Compliance Task Executions showing all 3 compliance scans finished at 100% — IT-Grundschutz Ingress in 11 minutes, EulerOS in 4 hours, IT-Grundschutz Nodes still running](/images/blog-images/greenbone-on-kubernetes/07.png)
*Compliance task execution times. The ingress compliance scan (single host, 72 VTs) finished in 11 minutes. The multi-host scans took longer.*

---

## 13. Reports Overview

After everything completed, the reports page gives a clean summary across all five scans:

![GSA Reports page showing all 5 scan reports — infra and ingress scans with high/medium findings, 3 WordPress scans with the critical WP Reset finding visible in the max severity column](/images/blog-images/greenbone-on-kubernetes/03.png)
*All 5 reports. The max severity column immediately surfaces the critical WordPress finding (8.8) and the medium infrastructure items (5.0). The severity distribution bar chart at the top summarises across all reports.*

---

## 14. Running It Long-Term

A few notes on operating this past initial setup:

**Scan scheduling:** The full infrastructure scan (198k VTs, 7 hosts) ran overnight and consumed significant CPU on the node where openvas runs. Don't schedule full scans during the day.

**Result retention:** Plan for 1–2Gi of postgres growth per completed full scan. The 30Gi PVC is sized conservatively for a few months of regular scanning. Add a rotation policy if you're scanning frequently.

**Feed freshness:** The feed-service pod syncs the NVT library automatically every hour. During sync, gvmd enters `StateVTSyncing` for ~3 minutes — existing scans continue but new ones can't start. This is why the scan appeared to stall briefly during one of its runs.

**Authenticated vs unauthenticated:** The SSH credential scanning (authenticated mode) found the weak MAC algorithm issue. An unauthenticated scan would have missed it because there's no CVE-mapped service exposure — it's a configuration weakness only visible once you can query the host's sshd directly. If you're scanning internal infrastructure, always use credentials.

**Integration with Wazuh:** These tools are complementary. Wazuh catches what happens on the host in real time. Greenbone tells you what the host looks like to an attacker from the network. The WP Reset plugin vulnerability — Greenbone found it sitting on the server; Wazuh would catch if anything tried to exploit it. Run both.

---

## 15. Summary

Greenbone on Kubernetes works. The setup requires fixing a few undocumented sharp edges (postgres memory limits, API field names, credential schema, alive detection with WireGuard IPs), but each one has a clear fix once you understand what's happening.

The payoff: a full-featured vulnerability scanner running on the same cluster as your workloads, scanning everything from internal infrastructure to external web apps, with a persistent audit trail of every finding.

What it found in this lab that I wouldn't have caught otherwise: a forgotten WordPress plugin with two critical CVEs, SSH MAC algorithm misconfigs on every node, and a full picture of which Kubernetes internal services are using self-signed certs. Not catastrophic findings — but not nothing either.

The goal isn't a perfect score. The goal is knowing what's actually in your environment.

---

*Cluster: RKE2 v1.32 on Proxmox, 3 masters + 3 workers, Longhorn storage. Greenbone: gvm-lite-stack v0.30.0, openvasd, gvmd-lite. All traffic over WireGuard VPN.*
