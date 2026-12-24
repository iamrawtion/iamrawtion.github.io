---
title: "Deploying Wazuh on Kubernetes: A Home Lab Security Platform That Actually Catches Things"
date: "2026-12-19"
category: "Security"
tags: ["Wazuh", "Kubernetes", "Security", "DevSecOps", "Homelab"]
excerpt: "How I deployed Wazuh on a 6-node RKE2 cluster, connected 10 agents, and what it actually caught — plus four real incidents from a previous job that this tool would have surfaced."
author: "Roshan Nagekar"
---

## 1. The Orange Tile

A few weeks ago I had what I'd call a "wait, what?" moment. I was looking at the Wazuh Vulnerability Detection dashboard and saw an entry flagged in orange. Not red — orange. I nearly scrolled past it.

CVSS 7.8. Local privilege escalation on the kernel version running on the hypervisors. The hosts hadn't been patched in a while because "they're not exposed." Wrong mental model. A hypervisor running 6+ VMs is the most consequential machine in the environment. If you pop a hypervisor, you own every VM on it.

The package had been installed months earlier as a dependency for something since deleted. It was just sitting there. The fix was two commands and a reboot.

That orange tile is what this post is about — not the tile itself, but how to build the system that shows it to you. This is a walkthrough of deploying Wazuh on a 6-node RKE2 cluster on Proxmox, connecting 10 hosts as agents, and what actually came out of it. No synthetic alerts, no sample data — real findings from a real lab.

We'll also look at four incidents from a previous job that this tool would have caught. Names and companies left out, for everyone's peace of mind.

---

## 2. What is Wazuh?

Wazuh is an open-source security monitoring platform. It has four main components:

| Component | Role |
|-----------|------|
| **Manager** | Rule engine, alert processor, agent coordinator |
| **Indexer** | OpenSearch cluster — stores all events and alerts |
| **Dashboard** | Web UI built on OpenSearch Dashboards |
| **Agent** | Lightweight process installed on each monitored host |

The manager is the brain. Agents connect to it, send their log data and syscall events, and the manager runs rules against everything in real time. Enriched alerts go to the indexer, and the dashboard queries the indexer to show you what's happening.

The key capabilities:

- **File Integrity Monitoring (FIM):** watches directories with inotify and alerts on any file create/modify/delete, with SHA256 before/after, owner, and permissions.
- **Vulnerability Detection:** pulls NVD CVE feeds and correlates them against every agent's installed package list automatically.
- **Security Configuration Assessment (SCA):** runs CIS benchmark checks on each agent and scores every control pass/fail.
- **System inventory (Syscollector):** lists processes, packages, open ports, and users on every agent.
- **Active response:** takes action automatically — like blocking an IP in the firewall — when a rule fires.
- **Compliance mapping:** maps alerts to PCI DSS, GDPR, HIPAA, NIST 800-53, and MITRE ATT&CK.

Think of it as a security guard who never sleeps, never takes chai breaks, and writes everything down.

![Wazuh overview dashboard showing 10 active agents, security event counts by severity](/images/blog-images/wazuh-on-kubernetes/1.png)
*Overview with 10 active agents after a few days of data collection. The 145 high-severity events are what I actually care about day-to-day.*

---

## 3. Why Put It on a Homelab?

I run a home lab partly for learning and partly because I teach DevOps and want to show students real tools under real conditions, not screenshots from vendor marketing. I'd been meaning to set up a SIEM for the lab for a while, and Wazuh kept coming up as the open-source option worth running.

The other reason: you don't want to learn a security tool for the first time during a real incident. A homelab is where you get to break things on purpose, make configuration mistakes without consequences, and actually understand what the alerts mean before you depend on them.

Short version: I didn't just want to know how to deploy it. I wanted to know what it catches.

---

## 4. Architecture

Here's how the setup looks on my cluster.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        WIREGUARD VPN (192.168.x.x)                      │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    KUBERNETES CLUSTER (RKE2)                      │   │
│  │                                                                   │   │
│  │  ┌─────────────────────────────────────────────────────────────┐ │   │
│  │  │                   WAZUH NAMESPACE                            │ │   │
│  │  │                                                              │ │   │
│  │  │  ┌──────────────────┐    ┌────────────────────────────────┐ │ │   │
│  │  │  │  wazuh-manager   │    │        wazuh-indexer           │ │ │   │
│  │  │  │  ─────────────   │    │  ──────────────────────────    │ │ │   │
│  │  │  │  master-0 (1x)   │───▶│  indexer-0  (OpenSearch)      │ │ │   │
│  │  │  │  worker-0 (2x)   │    │  indexer-1  (OpenSearch)      │ │ │   │
│  │  │  │                  │    │  indexer-2  (OpenSearch)      │ │ │   │
│  │  │  │  Longhorn PVCs:  │    │                                │ │ │   │
│  │  │  │  30Gi (master)   │    │  Longhorn PVCs: 20Gi each     │ │ │   │
│  │  │  │  2Gi (workers)   │    └────────────────────────────────┘ │ │   │
│  │  │  └──────────────────┘               │                        │ │   │
│  │  │          │                          │                        │ │   │
│  │  │          ▼                          ▼                        │ │   │
│  │  │  ┌──────────────────────────────────────────────────────┐   │ │   │
│  │  │  │               wazuh-dashboard (1x)                   │   │ │   │
│  │  │  │               ClusterIP svc → nginx ingress          │   │ │   │
│  │  │  └──────────────────────────────────────────────────────┘   │ │   │
│  │  │                                                              │ │   │
│  │  │  ┌──────────────────────────────────────────────────────┐   │ │   │
│  │  │  │  MetalLB LoadBalancer (192.168.50.101)                │   │ │   │
│  │  │  │  :1514 agent events  :1515 enrollment  :55000 API    │   │ │   │
│  │  │  └──────────────────────────────────────────────────────┘   │ │   │
│  │  └─────────────────────────────────────────────────────────────┘ │   │
│  │                                                                   │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │   │
│  │  │   master1    │  │   master2    │  │   master3    │           │   │
│  │  │192.168.100.9 │  │192.168.100.10│  │192.168.100.11│           │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘           │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │   │
│  │  │    node1     │  │    node2     │  │    node3     │           │   │
│  │  │192.168.100.5 │  │192.168.100.6 │  │192.168.100.7 │           │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘           │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                 PROXMOX HYPERVISORS                               │   │
│  │  c1 (192.168.100.2)  c2 (192.168.100.3)  c3 (192.168.100.4)    │   │
│  │  hosts node1+master1  hosts node2+master2  hosts node3+master3  │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │  GATEWAY (192.168.100.1)                                          │   │
│  │  WireGuard router · Nginx Proxy Manager · Uptime Kuma            │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  WAZUH AGENTS (all 10 hosts above run wazuh-agent v4.14.11)             │
│  Groups: k8s-masters (3) · k8s-workers (3) · proxmox-hypervisors (3)   │
│          gateway (1)                                                     │
│                                                                          │
│  AWS CLOUDTRAIL → S3 → manager aws-s3 wodle → indexer                  │
└─────────────────────────────────────────────────────────────────────────┘
```

The cluster is a 3-master 3-worker RKE2 setup running on Proxmox, with a separate gateway host doing WireGuard routing and reverse proxying. The Wazuh dashboard is exposed through nginx ingress → Nginx Proxy Manager on the gateway, DNS-only inside the VPN — never reachable from the open internet.

The manager runs in a master/worker cluster inside the `wazuh` namespace. The indexer is a 3-node OpenSearch cluster backed by Longhorn persistent volumes. Agents run on every host — K8s nodes, Proxmox hypervisors, and the gateway.

| Component | Replicas | Storage | Resources |
|-----------|----------|---------|-----------|
| Manager Master | 1 | 30Gi Longhorn | 500m–1000m CPU / 512Mi–2Gi RAM |
| Manager Worker | 2 | 2Gi Longhorn each | 250m–500m CPU / 256Mi–1Gi RAM |
| Indexer (OpenSearch) | 3 | 20Gi Longhorn each | 500m–2000m CPU / 2Gi–4Gi RAM |
| Dashboard | 1 | — | 250m–500m CPU / 512Mi–1Gi RAM |

---

## 5. Prerequisites

**Hardware (what this runs on):**
- 3 control plane VMs: 2 vCPU, 4GB RAM each (Proxmox, Ubuntu 22.04)
- 3 worker VMs: 4 vCPU, 8GB RAM each (Proxmox, Ubuntu 22.04)
- 3 Proxmox hypervisors: physical hosts, Debian-based
- 1 gateway VM: 2 vCPU, 2GB RAM

**Cluster:** RKE2 v1.32, Longhorn storage, MetalLB, Calico CNI, nginx ingress

**Tools:** `kubectl`, `kustomize`, `docker` (for cert generation), `openssl`

> **Heads-up:** The indexer needs at least 2Gi RAM per node or it OOMKills on startup. The manager master needs at least **30Gi** of storage — the Wazuh 4.14 vulnerability scanner decompresses its CVE feed database to ~11G, then the content-updater downloads incremental updates alongside it (~8G staging). The upstream default of 5Gi will fill up and kill the scanner every time it tries to run. We hit this three times before settling on 30Gi.

---

## 6. Deploying Wazuh

### 6.1 Getting the manifests

Wazuh doesn't publish a working Helm chart — the official Helm repo returns 403. Use their official Kubernetes manifests with a Kustomize overlay:

```bash
git clone https://github.com/wazuh/wazuh-kubernetes.git
cp -r wazuh-kubernetes/wazuh devops-tools/v4c/wazuh/upstream-base
```

### 6.2 Certificates

```bash
cd devops-tools/v4c/wazuh
mkdir -p certs/indexer_cluster certs/dashboard_http

docker run --rm -v $(pwd)/certs:/certs wazuh/wazuh-certs-generator:0.0.2 \
  --config /certs/config.yml

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/dashboard_http/key.pem \
  -out certs/dashboard_http/cert.pem \
  -subj "/CN=wazuh-dashboard"
```

Add private keys to `.gitignore`:

```
certs/indexer_cluster/*-key.pem
certs/dashboard_http/key.pem
```

### 6.3 Configuration changes

The Kustomize overlay applies eight patches — storage class (Longhorn), resource limits, MetalLB service for agents, enrollment password, ossec.conf overrides, dashboard ClusterIP downgrade, and AWS credentials mount.

Key `ossec.conf` sections to get right:

```xml
<vulnerability-detection>
  <enabled>yes</enabled>
  <index-status>yes</index-status>
  <feed-update-interval>60m</feed-update-interval>
</vulnerability-detection>

<!-- This block is REQUIRED for vulnerability scanning in Wazuh 4.9+.
     Without it the scanner starts and immediately exits with no useful error. -->
<indexer>
  <enabled>yes</enabled>
  <hosts>
    <host>https://indexer:9200</host>
  </hosts>
  <ssl>
    <certificate_authorities>
      <ca>/etc/ssl/root-ca.pem</ca>
    </certificate_authorities>
    <certificate>/etc/ssl/filebeat.pem</certificate>
    <key>/etc/ssl/filebeat.key</key>
  </ssl>
</indexer>

<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>600</timeout>
</active-response>
```

### 6.4 Bringing it up

```bash
kubectl apply -f devops-tools/v4c/wazuh/wazuh-namespace.yaml
kubectl apply -k devops-tools/v4c/wazuh/
```

Watch pods come up — the indexer takes ~3 minutes for OpenSearch to elect a primary:

```bash
kubectl get pods -n wazuh -w
```

Expected final state:

```
wazuh-dashboard-xxxxx          1/1   Running
wazuh-indexer-0                1/1   Running
wazuh-indexer-1                1/1   Running
wazuh-indexer-2                1/1   Running
wazuh-manager-master-0         1/1   Running
wazuh-manager-worker-0         1/1   Running
wazuh-manager-worker-1         1/1   Running
```

### 6.5 First login

Default credentials are `admin` / `SecretPassword`. Change both immediately — the admin password is used by the manager's filebeat process to write alerts to the indexer, so update the relevant secrets and restart pods after changing.

![Wazuh overview dashboard showing active agents and alert counts](/images/blog-images/wazuh-on-kubernetes/1.png)

---

## 7. Enrolling Agents

Create agent groups before installing agents, or they'll loop on `Invalid group: k8s-masters. Unable to add agent`:

```bash
kubectl exec -n wazuh wazuh-manager-master-0 -- bash -c '
TOKEN=$(curl -sk -X POST https://localhost:55000/security/user/authenticate \
  -u wazuh-wui:"MyS3cr37P450r.*-" | python3 -c "import sys,json; print(json.load(sys.stdin)[\"data\"][\"token\"])")
for group in k8s-masters k8s-workers proxmox-hypervisors gateway; do
  curl -sk -X POST "https://localhost:55000/groups" \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d "{\"group_id\": \"$group\"}" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d[\"message\"])"
done
'
```

Install agent on Ubuntu hosts:

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | \
  gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && \
  chmod 644 /usr/share/keyrings/wazuh.gpg

echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | \
  tee /etc/apt/sources.list.d/wazuh.list

apt-get update

WAZUH_MANAGER="192.168.50.101" \
WAZUH_AGENT_GROUP="k8s-masters" \
WAZUH_REGISTRATION_PASSWORD="YourEnrollmentPassword" \
apt-get install -y wazuh-agent

systemctl daemon-reload && systemctl enable --now wazuh-agent
```

After enrollment, all agents appear in the dashboard:

![Wazuh endpoints list showing all 10 agents active across 4 groups](/images/blog-images/wazuh-on-kubernetes/2.png)
*All 10 agents active. Groups let you apply different policies per host tier.*

---

## 8. Taking the Dashboard for a Spin

**Threat Hunting** is the primary working view. Everything that fires a rule ends up here, tagged with MITRE ATT&CK technique, agent, severity, and rule group.

![Threat Hunting dashboard showing 2754 total alerts, 145 at level 12+, MITRE ATT&CK wheel](/images/blog-images/wazuh-on-kubernetes/3.png)
*2,754 total alerts across 24 hours. The MITRE wheel on the right shows which attack tactics have fired.*

**Vulnerability Detection** after the first full CVE scan:

![Vulnerability Detection dashboard — 67 Critical, 2359 High, 5176 Medium across agents](/images/blog-images/wazuh-on-kubernetes/16.png)
*67 Critical, 2,359 High on the first scan. ImageMagick appearing in the top packages was a surprise — installed for a one-off task months ago and never removed.*

**SCA / CIS Benchmark** scores every agent automatically:

![SCA: CIS Ubuntu 24.04 LTS Benchmark — 48% score, 119 passed, 125 failed out of 279 checks](/images/blog-images/wazuh-on-kubernetes/6.png)
*48% on the first run — not great, but every Failed line is a specific, actionable remediation.*

**MITRE ATT&CK** view per agent:

![MITRE ATT&CK dashboard showing Defense Evasion, Initial Access, Persistence, Privilege Escalation](/images/blog-images/wazuh-on-kubernetes/7.png)

**Compliance dashboards** — PCI DSS, GDPR, HIPAA, NIST 800-53, TSC — all built in, no configuration required:

![PCI DSS compliance dashboard](/images/blog-images/wazuh-on-kubernetes/8.png)

![NIST 800-53 dashboard — 297 total alerts, top requirements CM.1 and AU.14](/images/blog-images/wazuh-on-kubernetes/11.png)

**File Integrity Monitoring** — a CNI cert rotation across all K8s nodes at once:

![FIM Events showing integrity checksum changed on /etc/cni/net.d/calico-kubeconfig across all K8s nodes within 15 seconds](/images/blog-images/wazuh-on-kubernetes/15.png)
*Six hits in 15 seconds, all the same file. Simultaneity made it obviously automated. The same mechanism catches targeted changes just as reliably.*

---

## 9. Four Incidents, and How Wazuh Would Have Helped

The setup is the easy part. The real question is: what would this tool have done for me back when things went wrong?

Here are four stories from a previous job. Names and companies left out, for everyone's peace of mind.

---

### 9.1 The Ghost Who Still Worked Here

One day we spotted a process running on a server. Nobody knew what it was.

So we checked the owner. It belonged to a guy who had left the company **five or six years earlier**.

For a minute it felt like a horror film. Ex-employee, still logged in, years later? We started digging.

The truth was boring and much worse. He had written some scripts long ago. Those scripts still ran under his user account. And our current employees were still running them, every day, without knowing whose name was on them.

Nobody had hacked anything. We had just never cleaned up.

We fixed it by moving the scripts to a proper **system user** and getting rid of the old account. But the lesson stayed: **an account nobody owns is an account anybody can use.**

**Where Wazuh fits:**
- **Syscollector** keeps an inventory of processes and the users running them on every agent. A process owned by a user who shouldn't exist is easy to spot.
- **Auth log rules** flag logins and `sudo` use by accounts.
- **Custom rules** can alert when a process runs as a user on a "should be disabled" list.

---

### 9.2 Rocket Singh and the Video Server

We had more than a hundred servers. One of them was meant to process video.

It wasn't processing any video. But its CPU was busy. Very busy.

We looked closer and found an unknown process, plus GCC and other build tools that had no business sitting on a video box. One more layer down, we found it: a **Bitcoin miner**, happily turning our electricity bill into someone else's crypto.

How did it get there? That server had been taken outside the VPN for some reason. Nobody ever put it back. An open door, left open for months.

Some people said it might be an outsider. Others said maybe it was an insider doing a side business on company hardware. We never found out who. We killed the process and closed the door.

Our CEO summed it up perfectly: "Looks like we have a **Rocket Singh** in the company."

*(For readers outside India: in the 2009 Bollywood film* Rocket Singh: Salesman of the Year*, the hero quietly runs his own startup from inside his employer's office, using their phones, their desks and their customers. Our miner had the same business model.)*

**Where Wazuh fits:**
- **Syscollector** inventory shows unexpected processes and packages — like compilers on a production server.
- **Custom rules** can alert on outbound connections to stratum mining pool endpoints. Rule 100007 in this lab matched exactly this pattern and fired in the first week.
- **SCA** would have nagged about the exposed, unhardened server.
- **Vulnerability detection** shows the holes someone might have used to get in.

![Threat Hunting filtered to local rule group — 113 total alerts, 93 at level 12 or above](/images/blog-images/wazuh-on-kubernetes/14.png)
*Custom rule alerts in Threat Hunting. Rule 100007 (crypto miner pattern) fired in the first week of running the lab.*

---

### 9.3 The Nigerian Client Who Wasn't

One day we noticed traffic hitting our servers from **Nigeria**. We had no customers there.

The first instinct was simple: set up Fail2ban or a firewall rule and block it.

Then someone remembered. The business team had been talking to a Nigerian client. Maybe the deal went through and nobody told the tech team. (If you've worked in a company, you know this is not a wild theory.) Blocking a new paying client on day one is a great way to get invited to a long meeting.

So we almost left it alone.

Then we checked the timeline. The traffic had been coming in for **more than a month**. The talks with the client had started about **one week** earlier.

The maths didn't work. This wasn't our new client. We blocked it.

The lesson: **context is good, but timestamps are better.** Check how long something has been happening before deciding what it is.

**Where Wazuh fits:**
- **GeoIP enrichment** adds country and city to source IPs in every alert, so this pattern jumps out immediately.
- **Historical search** in the indexer shows exactly when traffic from a location started. That would have answered our question in two minutes.
- **SSH and web server rules** catch brute-force attempts and scanning.
- **Active response** (`firewall-drop`) can block offending IPs automatically, with a timeout — so you don't lock out a real client forever.

---

### 9.4 Back to Orange: Severity Is Not a Design Choice

Remember the orange tile from the opening?

Wazuh gives every rule a **level from 0 to 15**. The dashboard groups these:

| Level | Severity label |
|-------|---------------|
| 1–3 | Low |
| 4–7 | Medium |
| 8–11 | High |
| 12–15 | Critical |

The important bit: the severity comes from **what happened**, not from how anyone feels about it. Nobody gets to pick orange because red makes the quarterly review look bad.

If an alert is genuinely noisy or overrated for your environment, the honest fix is to **tune the rule**, not to repaint it. Wazuh lets you override levels with local rules, and that change is written down, version-controlled, and explainable.

```xml
<!-- Example: downgrade a noisy rule for your environment -->
<group name="local,">
  <rule id="100099" level="5" overwrite="yes">
    <if_sid>5503</if_sid>
    <description>PAM login success - downgraded for this environment</description>
  </rule>
</group>
```

And no, there is no "green" option for critical. We checked.

---

## 10. Gotchas from My Deployment

**`<ca_verification>` in the wrong place.** Not a valid element inside `<active-response>` — it belongs in `<auth>`. The manager pod shows Running but wazuh-analysisd refuses to start. Always check `/var/ossec/logs/ossec.log` first.

**The `<ruleset>` block is mandatory for custom rules.** Without it, only the built-in ruleset loads. Add `<rule_dir>etc/rules</rule_dir>` pointing at the PVC-backed path.

**The `<indexer>` block is required for vulnerability scanning.** The `<vulnerability-detection>` block alone is not enough in Wazuh 4.9+. The scanner is a separate internal module that needs an explicit `<indexer>` block to connect to OpenSearch. Without it the module starts and immediately exits with `Missing enabled field` — no useful error, nothing in the logs pointing to the missing block.

**`discovery.seed_hosts` must list all indexer nodes.** The upstream `opensearch.yml` only lists `wazuh-indexer-0.wazuh-indexer`. If indexer-0 restarts, it can't rediscover the cluster (`ERROR ClusterFormationFailure - no master nodes discovered`). Fix:

```yaml
discovery.seed_hosts:
  - wazuh-indexer-0.wazuh-indexer
  - wazuh-indexer-1.wazuh-indexer
  - wazuh-indexer-2.wazuh-indexer
```

**Manager master PVC needs 30Gi minimum.** Hit "No space left on device" three times — at 5Gi, 10Gi, and 20Gi — before settling on 30Gi.

**AWS credentials mount at `/root/.aws/credentials`, not `/var/ossec/.aws/credentials`.** The wazuh-modulesd process runs with `HOME=/root`. Not documented anywhere obvious.

**Custom rules file path matters.**

| Path | Backed by | Survives pod restart? |
|------|-----------|----------------------|
| `/var/ossec/etc/rules/` | Longhorn PVC | ✅ Yes |
| `/var/ossec/ruleset/rules/` | Container overlay | ❌ No |

The `PUT /rules/files/{filename}` API has a bug in 4.14.11 (`UnboundLocalError`). Use `kubectl cp` instead:

```bash
kubectl cp local_rules.xml wazuh/wazuh-manager-master-0:/var/ossec/etc/rules/local_rules.xml
kubectl exec -n wazuh wazuh-manager-master-0 -- /var/ossec/bin/wazuh-analysisd -t 2>&1 | grep -v WARNING
kubectl exec -n wazuh wazuh-manager-master-0 -- /var/ossec/bin/wazuh-control restart
```

---

## 11. What's Next

- Alerting to Discord for high-severity events
- More custom rules covering the incident patterns from Section 9
- Auto-enrollment for new lab VMs via provisioning hooks
- CloudTrail coverage expansion to all regions with rules for `DeleteTrail`, `StopLogging`
- Using the lab in an upcoming DevSecOps module for students

---

## 12. Wrapping Up

Every one of those four incidents had the same root cause. Not hackers. Not genius attackers. Just **nobody was looking**.

A ghost account nobody cleaned up. A server nobody put back behind the VPN. Traffic nobody checked the history of. A critical finding somebody wanted in a softer colour.

Wazuh won't fix your processes for you. But it makes it very hard to say "we didn't know."

And if anyone asks you to change the alert colour to orange, send them this post.

---

**Repo:** All manifests are at `devops-tools/v4c/wazuh/` in the [training-center repo](https://github.com/vforeseetech/training-center). The cert files (`*-key.pem`) are gitignored — regenerate from the cert generator container before redeploying.
