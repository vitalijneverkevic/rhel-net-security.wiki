
This page explains how to set up the three RHEL 8 virtual machines required for the lab. We'll show both:

- **Manual setup using Bash scripts** (for customers unfamiliar with Ansible)
- **Automated setup using Ansible** (recommended)

---

## Lab Machines Overview

| Host Name     | Role                   | Key Components            |
| ------------- | ---------------------- | ------------------------- |
| `app-srv`     | Web Application Server | httpd, mqtt client        |
| `backend-srv` | Database Server        | mariadb-server            |
| `control-box` | Operator Node          | Ansible, mosquitto broker |

All systems must run **RHEL 8** and have network access to each other.

---

## Option A: Bash-Only Setup (No Ansible Required)

Run these commands on each VM respectively.

### On `app-srv`:

```bash
sudo dnf install -y httpd mariadb mariadb-server mosquitto-clients
sudo systemctl enable --now httpd
```

### On `backend-srv`:

```bash
sudo dnf install -y mariadb-server
sudo systemctl enable --now mariadb
```

### On `control-box`:

```bash
sudo dnf install -y ansible mosquitto mosquitto-clients conntrack-tools lsof tcpdump
sudo systemctl enable --now mosquitto
```

Ensure `/etc/hosts` is populated so VMs can resolve each other by hostname:

```bash
# Example for all 3 VMs:
10.0.0.10 control-box
10.0.0.11 app-srv
10.0.0.12 backend-srv
```

---

## Option B: Ansible-Based Setup (Recommended)

### Step 1: Ansible Inventory

Create `inventory.ini`:

```ini
[control]
control-box

[app]
app-srv

[db]
backend-srv

[all:vars]
ansible_user=root
```

### Step 2: Playbooks

#### `setup_control_box.yml`

```yaml
- hosts: control
  become: true
  tasks:
    - name: Install required packages
      dnf:
        name:
          - ansible
          - mosquitto
          - mosquitto-clients
          - conntrack-tools
          - tcpdump
          - lsof
        state: present
    - name: Enable mosquitto
      service:
        name: mosquitto
        enabled: true
        state: started
```

#### `setup_app_server.yml`

```yaml
- hosts: app
  become: true
  tasks:
    - name: Install httpd and MQTT client
      dnf:
        name:
          - httpd
          - mariadb
          - mosquitto-clients
        state: present
    - name: Enable and start httpd
      service:
        name: httpd
        enabled: true
        state: started
```

#### `setup_db_server.yml`

```yaml
- hosts: db
  become: true
  tasks:
    - name: Install mariadb-server
      dnf:
        name: mariadb-server
        state: present
    - name: Enable and start mariadb
      service:
        name: mariadb
        enabled: true
        state: started
```

### Step 3: Run the Setup

From your `control-box`, execute:

```bash
ansible-playbook -i inventory.ini setup_control_box.yml
ansible-playbook -i inventory.ini setup_app_server.yml
ansible-playbook -i inventory.ini setup_db_server.yml
```

---

## Summary

After completing either Bash or Ansible setup:

- `control-box` will act as the orchestrator and traffic simulator
- `app-srv` will serve HTTP and receive MQTT
- `backend-srv` will accept MySQL connections

You now have a working lab that reflects a simplified FSI architecture using only RHEL-native components. Next, proceed to the [Lab Tutorial](./Lab_Tutorial) to simulate traffic and begin telemetry collection.

