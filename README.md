
# Ansible Setup and Connectivity Verification

```architecturediagram
# Architecture Diagram

```text
                    +---------------------------+
                    |   Ansible Control Node    |
                    |---------------------------|
                    | • Ansible Installed       |
                    | • SSH Private Key         |
                    | • Inventory (hosts.ini)  |
                    | • Ad-hoc Commands         |
                    +------------+--------------+
                                 |
                     SSH (Port 22)
                                 |
          +----------------------+----------------------+
          |                                             |
          |                                             |
          v                                             v
+-------------------------+              +-------------------------+
|      Web Server 1       |              |      Web Server 2       |
|-------------------------|              |-------------------------|
| Ubuntu                  |              | Ubuntu                  |
| Python 3                |              | Python 3                |
| Managed by Ansible      |              | Managed by Ansible      |
+-------------------------+              +-------------------------+
```


> Bootstrap means: Preparing a new server so it is ready to perform its intended job.

## Objective

In this lab, you will:

* Install Ansible on the control node.
* Configure SSH authentication.
* Create an Ansible inventory.
* Verify connectivity with managed nodes.
* Execute basic Ansible ad-hoc commands.

---

# Lab Environment

| Host                     | Purpose                     |
| ------------------------ | --------------------------- |
| **ansible-control-node** | Control Node (Runs Ansible) |
| **web-server-1**         | Managed Node                |
| **web-server-2**         | Managed Node                |

---

# Security Group Configuration

Allow the following inbound rules for your EC2 instances:

| Port   | Protocol | Purpose                                               |
| ------ | -------- | ----------------------------------------------------- |
| **22** | TCP      | SSH access between the control node and managed nodes |
| **80** | TCP      | HTTP access to view the deployed web application      |

**Outbound Rules**

* Allow All (Default)

---

# Step 1: Install Ansible

SSH into the **ansible-control-node** and install Ansible.

```bash
sudo apt update
sudo apt install ansible -y
```

Verify the installation.

```bash
ansible --version
```

---

# Step 2: Configure SSH Private Key

Navigate to the SSH directory.

```bash
cd ~/.ssh
```

Create a private key file.

```bash
vim ansible_key
```

Paste your private key, then save the file.

Update the file permissions.

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/ansible_key
```

---

# Step 3: Verify SSH Connectivity

Test the SSH connection to one of the managed nodes.

```bash
ssh -i ~/.ssh/ansible_key ubuntu@<web-server-1-public-ip>
```

Exit the server.

```bash
exit
```

---

# Step 4: Create the Inventory File

Create a directory for your Ansible configuration.

```bash
mkdir ansible
cd ansible
```

Create the inventory file.

```bash
vim hosts
```

Add the following configuration.

```ini
[servers]
server1 ansible_host=<web-server-1-public-ip>
server2 ansible_host=<web-server-2-public-ip>

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

Save the file.

---

# Step 5: Verify the Inventory

Display the inventory in YAML format.

```bash
ansible-inventory --list -y -i /home/ubuntu/ansible/hosts
```

---

# Step 6: Test Connectivity

Verify that Ansible can communicate with all managed nodes.

```bash
ansible all \
-m ping \
-i /home/ubuntu/ansible/hosts \
--private-key=~/.ssh/ansible_key
```

Expected output:

```text
server1 | SUCCESS
server2 | SUCCESS
```

---

# Step 7: Execute Ad-hoc Commands

### Check Available Memory

```bash
ansible all \
-a "free -h" \
-i /home/ubuntu/ansible/hosts \
--private-key=~/.ssh/ansible_key
```

### Check System Uptime

```bash
ansible all \
-a "uptime" \
-i /home/ubuntu/ansible/hosts \
--private-key=~/.ssh/ansible_key
```

---

# Summary

In this lab, you successfully:

* Installed Ansible on the control node.
* Configured SSH key-based authentication.
* Created an Ansible inventory.
* Verified communication with managed nodes.
* Executed basic Ansible ad-hoc commands.
* Prepared the environment for running Ansible playbooks.

One small recommendation: instead of using `hosts` as the inventory filename, I'd use **`hosts.ini`** throughout the project. It's more descriptive for beginners and matches what you'll often see in tutorials and documentation.


