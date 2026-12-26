# Oracle Cloud

Ubuntu 24.04: one ARM instance (100 GB disk) and two AMD micros (50 GB each); private networking, NAT/HTTPS egress, Docker, Tailscale, Node.js 22, Pi 1.5.2, Herdr, and herdr-core (`hc`) installed by cloud-init.

## 1. Authenticate

Run from `oracle/`; configure `root.hcl` and use `~/.ssh/id_rsa.pub` for instance SSH.

All three VMs receive `ssh/termius.pub` and, when present, the operator's `~/.ssh/id_rsa.pub`. Existing VMs may require adding the Termius key to Ubuntu's `~/.ssh/authorized_keys` through existing SSH access; metadata changes alone do not guarantee guest access. Do not replace VMs just to add a key. SSH remains private through Bastion.

```sh
make auth
```

### A1 agent host prerequisites

A1 cloud-init installs OCI CLI with pipx. For an existing Ubuntu 24.04 host:

```sh
sudo apt-get update
sudo apt-get install -y pipx xdg-utils
sudo env PIPX_HOME=/opt/pipx PIPX_BIN_DIR=/usr/local/bin pipx install oci-cli
oci --version
```

The inspected Codex host has Terraform, Terragrunt, Python and `hc`, but lacks OCI CLI, pipx, a browser, `xdg-open`, and a graphical session. Optional browser packages:

```sh
sudo apt-get install -y snapd xvfb
sudo snap install firefox
```

Firefox needs an accessible graphical desktop; Xvfb alone does not provide remote viewing. Codex browser-control tools are supplied by the agent environment, not apt. Use a host browser you can control remotely to complete `make auth` and MFA; iPhone Safari cannot deliver a localhost callback to the host. Herdr terminal access alone is not browser access.

The stacks already use the `tf` profile with `SecurityToken`. Validate with `oci session validate --profile tf --auth security_token` before planning. Keep `~/.oci` outside the repository. Do not replace an existing A1 instance just to install these tools.

### A1 Instance Principal provisioning

`bootstrap/agent` matches only `agent_instance_ocid` in the dev compartment. It creates separate planning and workload provisioning policies. IAM, network, state-bucket, and A1 management remain administrator-only. Network use grants are limited to subnets/NSGs needed by workloads.

The provisioner can manage MySQL/HeatWave in dev; create/read/update Vaults and keys in dev (not delete/export/decrypt keys); read the `asre-mysql-secret` secret and bundles in dev; read network state; and read/create/overwrite eight exact workload state objects plus manage their lock objects. This includes the Tailscale state object; Tailscale still requires its separate scoped OAuth client. Network, A1 instance, and bootstrap states are read-only, with lock-only access for planning. The bootstrap state bucket and IAM resources remain administrator-only; Terraform applies to those bootstrap stacks require administrator credentials. State-object deletion is excluded. Vault/key creation must be compartment-scoped before their OCIDs exist; it is not restricted to one vault. MySQL grants include deletion outside Terraform. The named-secret grant is not an immutable secret-ID pin: the bootstrap verifies the expected vault/key/compartment.

AMD instance update/delete/power and VNIC mutation require `TfWorkload.Scope=amd`. An administrator creates the tag namespace/key in `bootstrap/agent`, then applies the AMD tags with a reviewed plan (stop unexpected replacements). Never tag A1, its VNIC, or shared resources; do not configure an automatic tag default. A1 can launch new instances and use tags but cannot administer tags, IAM, existing untagged instances, boot/block volumes, or shared network resources. Cloudflare resource access still requires separate Cloudflare credentials. After IAM propagation, reconfigure stack/dependency backends and retry normal locked plans. MySQL creation authorization is still unverified.

### Future Always Free workloads

| Service | Delegated scope |
| --- | --- |
| Object Storage | Only `asre-artifacts` and `asre-backups`; bucket/object CRUD, no pre-authenticated URLs, replication, retention locks, or object-version deletion |
| Notifications | New dev topics; mutations/subscriptions/publishing require `TfWorkload.Scope=notifications` |
| Monitoring | Dev metrics read, custom `asre` metrics write, alarm listing only |

Reserved state paths: `dev/ap-osaka-1/asre/storage/terraform.tfstate` and `dev/ap-osaka-1/asre/notifications/terraform.tfstate`. These stacks/resources are not created by this change. Future storage stacks must set `access_type=NoPublicAccess`; IAM bucket creation/update cannot enforce that setting. Existing named buckets need administrator review before granting access. Use the workload tag on topics at creation; do not change shared topics.

[Always Free limits](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm): free-only accounts have 20 GB combined object storage and 50,000 requests/month; Notifications has 1 million HTTPS and 1,000 email deliveries/month; Monitoring has 500 million ingestion and 1 billion retrieval points/month. Limits differ for paid/trial storage; permissions do not enforce free-tier limits. Compute, MySQL and Vault already have workload grants. Autonomous Database, NoSQL, APM, and Connector Hub are deferred until a concrete workload defines scoped access and secret handling. Block-volume mutation, Bastion, load balancers, shared logs/alarms, certificates/CAs, Resource Manager, IAM, network, and state-bucket management remain administrator-only.

An administrator must review/apply IAM first. The plan removes the unused API-key identity resources; keep administrator credentials through the migration. Do not merely remove them from state and leave a live key. Clean up retired local profiles/keys privately after revocation; no local files are removed automatically.

Then on A1:

```sh
export OCI_TF_AUTH=InstancePrincipal OCI_TF_PROFILE=tf-provision
export OCI_BASTION_CLIENT_CIDR="$(curl -fsS --max-time 15 https://api.ipify.org)/32"
oci --auth instance_principal --region ap-osaka-1 os object get \
  --namespace-name axyygu1yi2iu --bucket-name chechia-terraform-state \
  --name cloudflare/dev/global/abot/share/terraform.tfstate --file /dev/null
# From mysql-vault or a Cloudflare stack:
terragrunt hcl fmt
terragrunt run -- init -input=false
terragrunt run -- validate
terragrunt run -- plan -input=false
# Review before apply. See the MySQL bootstrap workflow below.
```

The CIDR lets network config parse for output reads; do not apply network changes. No OCI API key/profile is required. Cloudflare still needs Wrangler OAuth. All code on A1 may exercise permanent resource/state/secret privileges; it is not Unix-user-scoped. Avoid unrelated/untrusted workloads. Update the exact OCID after VM replacement and verify effective grants after IAM propagation. IAM bootstrap/state and compute writes remain administrator-only. Existing `make auth`/SecurityToken defaults are unchanged.

### MySQL credentials and boot disks

MySQL passwords are handled outside Terraform: [Vault/bootstrap workflow](dev/ap-osaka-1/asre/mysql/README.md). Populate Vault manually, run the script with an administrator to create/import the DB, then review the HeatWave plan. No Terraform password resource, password data source, or password output. Existing password-bearing state needs a separate migration; this script refuses it.

Compute instances preserve boot volumes on termination; backup policy remains disabled. Preservation is not a backup, and preserved disks are not automatically attached to replacement VMs. Review replacements, recovery steps, and retained-volume quota/cost separately.

## 2. Apply networking

Allow your computer's current public IPv4 `/32`, then review and apply the network plan.

```sh
export OCI_BASTION_CLIENT_CIDR="$(curl -fsS https://api.ipify.org)/32"
cd dev/ap-osaka-1/network
terragrunt hcl fmt
terragrunt run -- validate
terragrunt run -- plan
terragrunt run -- apply
```

## 3. Apply instances

Run from each stack directory: `dev/ap-osaka-1/asre/instance` and `dev/ap-osaka-1/asre/amd`.

```sh
terragrunt hcl fmt
terragrunt run -- validate
terragrunt run -- plan
terragrunt run -- apply
```

## 4. SSH

Run from `oracle/`; Bastion uses Ubuntu user `ubuntu` and deletes the session on exit.

```sh
make bastion-allow OCI_BASTION_CLIENT_CIDR=<your-current-public-ip>/32 # when your IP changes
make ssh # ARM
make ssh INSTANCE_DIR=dev/ap-osaka-1/asre/amd INSTANCE_INDEX=0 # or 1
```

## 5. Verify

Run on the host after cloud-init finishes.

```sh
sudo cloud-init status --wait
df -h /
sudo docker run --rm hello-world
sudo docker compose version
```

The AMD micros get a persistent 2 GB `/swapfile`, `vm.swappiness=20`, and earlyoom. Verify with `swapon --show` and `sysctl vm.swappiness`; configure existing hosts manually, without replacing them.

## 6. Phone access and Pi

On each VM, connect through Bastion and enroll interactively:

```sh
sudo tailscale up --ssh --hostname pi-hub # A1; use pi-worker1 / pi-worker2 on AMDs
tailscale status
```

Approve the login URL in your browser. Tag the ARM VM `tag:pi-hub` and the micros `tag:pi-worker`. No enrollment keys belong in cloud-init or Terraform state.

The [Tailscale stack](../tailscale/README.md) enables private MagicDNS. Keep DNS acceptance enabled (default); the three unique names resolve only inside the tailnet. For already enrolled VMs, use `sudo tailscale set --hostname <name> --accept-dns=true`. Use the actual names from `tailscale status` if a duplicate gets a suffix.

Merge these rules into your tailnet policy, replacing the login placeholder. Remove any existing broad rules that would override these restrictions.

```json
{
  "groups": {
    "group:operators": ["<your-tailnet-login>"]
  },
  "tagOwners": {
    "tag:pi-hub": ["group:operators"],
    "tag:pi-worker": ["group:operators"]
  },
  "grants": [
    {
      "src": ["group:operators"],
      "dst": ["tag:pi-hub", "tag:pi-worker"],
      "ip": ["tcp:22"]
    },
    {
      "src": ["tag:pi-hub"],
      "dst": ["tag:pi-worker"],
      "ip": ["tcp:22"]
    }
  ],
  "ssh": [
    {
      "action": "check",
      "src": ["group:operators"],
      "dst": ["tag:pi-hub", "tag:pi-worker"],
      "users": ["agent", "ubuntu"]
    },
    {
      "action": "accept",
      "src": ["tag:pi-hub"],
      "dst": ["tag:pi-worker"],
      "users": ["agent"]
    }
  ]
}
```

Enable Tailscale on your phone, then use an SSH app to connect to the hub's Tailscale IP as `agent`. In a project directory:

```sh
pi
```

Use Pi's `/login` to authenticate. Pi runs in the foreground; SSH disconnects can stop it. Pi has no native phone GUI or configured multi-agent orchestrator.

### Herdr and worker agents

As `agent`, save OpenAI credentials in `/home/agent/.pi/agent/auth.json`, mode `0600`; never in the repo. Each VM needs its own credentials:

```json
{"openai":{"type":"api_key","key":"<api-key>"}}
```

On A1 as `agent`, register both workers over MagicDNS, then open the persistent dashboard:

```sh
configure-herdr-workers # defaults: pi-worker1 and pi-worker2
# Or: configure-herdr-workers <worker1-magicdns-name-or-ip> <worker2-magicdns-name-or-ip>
herdr --session a1
```

Select each machine in the sidebar, enter its project directory, and run `pi --provider openai`. Detach with Ctrl+B, then Q. In an A1 shell pane, use `herdr --machine worker1 agent list`, then `herdr --machine worker1 agent prompt <target> '<task>' --wait`. Herdr does not automatically distribute tasks or copy projects or credentials.

`configure-herdr-workers` saves private SSH aliases and registers `worker1` / `worker2` in both Herdr TUI and herdr-core (separate runtimes). It can be rerun with the same hosts. `agent` lingering keeps terminals alive after logout, not reboot. To run and inspect a core-managed worker terminal from A1:

```sh
hc run --bg --on worker1 --cwd /home/agent --name pi pi --provider openai
hc ls
hc read worker1/pi --lines 100
hc send worker1/pi '<task>'
hc attach worker1/pi # Ctrl+\ detaches
```

Enroll all three VMs in the same tailnet. From the hub as `agent`, connect to either micro using its Tailscale IP (or MagicDNS name):

```sh
tailscale status
ssh agent@<micro-tailscale-ip>
# Run a worker command without opening a shell:
ssh agent@<micro-tailscale-ip> 'hostname'
```

Tailscale SSH uses tailnet identity; no shared SSH keys are needed. The policy above allows hub → micros, not micros → hub. For reverse access, add a grant from `tag:pi-worker` to `tag:pi-hub` for `tcp:22` and an SSH `accept` rule with the same source/destination and `users: ["agent"]`, then run `ssh agent@<hub-tailscale-ip>` from a micro. This provides SSH access, not automatic worker registration or job scheduling.

The `agent` account has no sudo or Docker-group access. Keep provider credentials in this account's private home, never the repository; grant only necessary OCI permissions and review plans before applying. Pi can execute shell commands as this account without an approval boundary.

The instance NSG allows outbound UDP 3478/41641 and HTTPS 443 for Tailscale DERP fallback. No public ingress is added; direct connections are not guaranteed. Keep OCI Bastion for recovery.

Existing VMs do not rerun cloud-init when metadata changes. Copy `scripts/setup-agents.sh` to each VM through Bastion and run `sudo bash setup-agents.sh hub` on ARM or `sudo bash setup-agents.sh worker` on each micro, then enroll. Copy `scripts/configure-herdr-workers.sh` to A1, install it with `sudo install -m 0755 configure-herdr-workers.sh /usr/local/bin/configure-herdr-workers`, and run `configure-herdr-workers` as `agent`. Do not replace VMs just to install these tools.

State is in the private, versioned `chechia-terraform-state` bucket; never delete it or commit state, credentials, or private keys. Replacing an instance deletes its boot disk; shrinking a disk requires replacement. Review instance plans carefully when changing cloud-init.

## Rex preview

New ARM/AMD hosts install checksum-verified Rex preview and start a persistent personal server as `agent`. Access uses existing Tailscale SSH; no public ingress, HTTPS certificates, auth keys, or host Tailscale upgrade are needed.

Existing hosts: copy both scripts from `oracle/scripts/` over SSH, then:

```sh
sudo sh install-rex.sh
sudo install -m 0755 configure-rex.sh /usr/local/bin/configure-rex
sudo loginctl enable-linger agent
sudo -H -u agent configure-rex
rex version
```

On iPhone, enable Tailscale and add `ssh://agent@100.120.109.21` (arm1) as a remote host in Rex. Complete any Tailscale identity check in the browser. Use the current host address from `tailscale status`; no separate Rex device enrollment is needed.

Optional built-in Tailscale: run `configure-rex rex-arm1 tailscale` as `agent` after reviewing sessions and stopping both `rex.socket` and `rex.service`. Enroll **without tags** using the iPhone's Tailscale account, enable MagicDNS/HTTPS certificates, and merge the operator → own devices TCP 443 grant from [the tailnet policy](../tailscale/dev/global/tailnet/policy.hujson) if needed. Add the HTTPS address from `rex server status` in the client. Never add `--allow-anonymous` or `--tailscale-allow-tailnet-members`. If enrollment preceded enabling HTTPS, retry with `rex server tailscale on`.

The helper persists listener options in a systemd user drop-in; `rex server start --tailscale` alone does not survive reboot. Logs: `sudo -H -u agent env XDG_RUNTIME_DIR=/run/user/$(id -u agent) journalctl --user -u rex`. Rollback: disable `rex.socket` and `rex.service` as `agent`; remove any optional Rex Tailscale device.

Do not apply cloud-init changes to existing VMs or replace their disks. The installer adds a repository-scoped signing key and rex-only apt pin; it replaces Ubuntu's unrelated `rex` package and tracks preview, not a fixed package version. Re-review the installer before updating its checksum.
