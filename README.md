### Pre-Staging Guide ###
Generate key on ansible control node and copy to hosts

Sudo visudo
Add this to bottom:
mcropsey ALL=(ALL:ALL) NOPASSWD:ALL


Install below collection:
ansible-galaxy collection install community.general

nmcli con mod "netplan-enp0s5" \
  ipv4.method manual ipv4.addresses 192.168.1.95/24 ipv4.gateway 192.168.1.1 \
  ipv4.dns "1.1.1.1,8.8.8.8" 

### Run Ansible Debian script and then the K8's Ansible script ###

ansible-playbook -i k8s-inventory.ini debian.yml

ansible-playbook -i k8s-inventory.ini microk8s-install.yml




⸻

# MicroK8s 4-Node HA Cluster Setup Guide

This guide walks you through manually forming a 4-node High Availability MicroK8s cluster using clean, reliable steps.

⸻

## Cluster Topology

Node	Role	IP Address
k8s1	Founder / Initial Control Plane	192.168.1.101
k8s2	Control Plane	192.168.1.102
k8s3	Control Plane	192.168.1.103
k8s4	Control Plane	192.168.1.104

Replace IP addresses and hostnames as needed for your environment.

⸻

# 1. Reset All Nodes (Optional but Recommended)

Run on all nodes:

sudo microk8s reset
sudo microk8s stop
sudo microk8s start

Check that each node is clean:

microk8s status

You should see:

high-availability: no

This ensures each node is starting fresh before joining the cluster.

⸻

# 2. Generate Join Tokens on the Founder Node (k8s1)

MicroK8s uses one-time tokens, so you must generate a unique token for each node you plan to join.

Run these commands on k8s1:

⸻

### Token for k8s2

microk8s add-node

Copy the join command that looks like:

microk8s join 192.168.1.101:25000/<tokenA>/<secretA>


⸻

### Token for k8s3

Run again on k8s1:

microk8s add-node

Copy the new join command:

microk8s join 192.168.1.101:25000/<tokenB>/<secretB>


⸻

### Token for k8s4

Run again on k8s1:

microk8s add-node

Copy the third join command:

microk8s join 192.168.1.101:25000/<tokenC>/<secretC>


⸻

# 3. Join Each Node Using Its Own Token

A node must join using its own unique token.

⸻

### On k8s2:

microk8s join 192.168.1.101:25000/<tokenA>/<secretA>


⸻

### On k8s3:

microk8s join 192.168.1.101:25000/<tokenB>/<secretB>


⸻

### On k8s4:

microk8s join 192.168.1.101:25000/<tokenC>/<secretC>

Do not reuse a token — MicroK8s tokens are single-use and expire after joining.

⸻

# 4. Verify the HA Cluster Status

You can run these commands on any node.

⸻

### Check cluster node membership

microk8s kubectl get nodes

Expected output:

k8s1   Ready   control-plane
k8s2   Ready   control-plane
k8s3   Ready   control-plane
k8s4   Ready   control-plane


⸻

### Check HA Status

microk8s status

Expected:

high-availability: yes

This confirms dqlite has formed a replicated control plane.

⸻

# Cluster Successfully Formed 🎉

You now have:
	•	A 4-node MicroK8s HA control-plane cluster
	•	Replicated k8s datastore via dqlite
	•	Automatic failover and redundancy

⸻

# Optional Next Steps

You may want to install:

- Metallb (LoadBalancer)

microk8s enable metallb:<start-ip>-<end-ip>

- Ingress

microk8s enable ingress

- DNS & Storage (if not already enabled)

microk8s enable dns storage

- RBAC, Metrics, Observability

microk8s enable rbac metrics-server


⸻

If you want, I can turn this into:
	•	A PDF guide
	•	A fully automated script
	•	A corrected Ansible playbook
	•	A one-command setup tool

Just tell me.
