

---

# 🚀 Ansible Refactoring, Static Assignments, Imports & Roles (101–104)

---

# 📖 Project Overview

This project demonstrates a complete **end-to-end DevOps automation pipeline** using:

* **Jenkins CI/CD**
* **Ansible Configuration Management**
* **Role-based Infrastructure Automation**
* **Static Assignments & Playbook Imports**
* **Multi-environment Deployment (Dev & UAT)**

It transitions from **monolithic playbooks** to a **modular, scalable architecture** suitable for real-world systems.

---

# 🎯 Project Goals

* Refactor Ansible code for scalability
* Introduce reusable roles
* Implement static assignments
* Use `import_playbook` for modular structure
* Automate artifact storage with Jenkins
* Deploy applications to Dev & UAT environments
* Maintain a clean CI/CD pipeline

---

# 🏗️ Project Structure

```bash
ansible-config-mgt/
│
├── inventory/
│   ├── dev.yml
│   ├── stage.yml
│   ├── uat.yml
│   └── prod.yml
│
├── playbooks/
│   └── common.yml
│
├── static-assignments/
│   ├── common.yml
│   ├── common-del.yml
│   └── uat-webservers.yml
│
├── roles/
│   └── webserver/
│       ├── defaults/
│       ├── handlers/
│       ├── meta/
│       ├── tasks/
│       └── templates/
│
└── site.yml
```

---

# ⚙️ Jenkins Setup (Project 101–102)

## 📦 Artifact Storage

```bash
sudo mkdir /home/ubuntu/ansible-config-artifact
sudo chmod -R 0777 /home/ubuntu/ansible-config-artifact
```

![](images/artifact.png)

---

## 🔌 Jenkins Plugin

* Copy Artifact Plugin

---

## 🧱 Jenkins Jobs

### 1. ansible job

* Runs Ansible playbooks

![](images/new%20item.png)
![](images/trigger.png)
![](images/copy.png)

---

### 2. save_artifacts job

* Triggered after ansible job
* Copies build artifacts to:

```bash
/home/ubuntu/ansible-config-artifact
```

![](images/arti.png)

---

# 🔄 CI/CD Flow

1. Developer pushes code to GitHub
2. Webhook triggers Jenkins job
3. Jenkins runs Ansible playbooks
4. Artifacts stored in:
   `/home/ubuntu/ansible-config-artifact`
5. Deployment executed on target servers

---

# ⚙️ Ansible Refactoring (101–102)

## 📌 Dev Environment

The **Dev environment** was used to:

* Test refactored playbooks
* Validate static assignments
* Ensure no breaking changes

---

## 📌 Entry Point (`site.yml`)

```yaml
---
- import_playbook: static-assignments/common.yml
- import_playbook: static-assignments/common-del.yml
- import_playbook: static-assignments/uat-webservers.yml
```

![](images/site-yml.png)
![](images/imports.png)

---

## 🔁 Static vs Dynamic Assignments

* `import_playbook` → Static (parsed before execution)
* `include_tasks` → Dynamic (executed at runtime)

Static imports improve:

* Performance
* Predictability
* Debugging

---

## 📌 Package Removal Playbook

```yaml
- name: Remove Wireshark from servers
  hosts: webservers, nfs, db
  become: yes
  tasks:
    - name: remove wireshark (yum)
      yum:
        name: wireshark
        state: removed

- name: Remove Wireshark from LB
  hosts: lb
  become: yes
  tasks:
    - name: remove wireshark (apt)
      apt:
        name: wireshark-qt
        state: absent
```

![](images/del-com.png)

---

# 🧩 Roles Implementation (103–104)

## 📌 Create Role

```bash
mkdir roles
cd roles
ansible-galaxy init webserver
```

---

## 📌 Configure Roles Path

Edit:

```bash
/etc/ansible/ansible.cfg
```

```ini
roles_path = /home/ubuntu/ansible-config-mgt/roles
```

---

## 📌 Webserver Role Tasks

```yaml
---
- name: Install Apache
  become: true
  yum:
    name: httpd
    state: present

- name: Install Git
  become: true
  yum:
    name: git
    state: present

- name: Clone Tooling Website
  become: true
  git:
    repo: https://github.com/<your-name>/tooling.git
    dest: /var/www/html
    force: yes

- name: Copy HTML content
  become: true
  command: cp -r /var/www/html/html/ /var/www/

- name: Start Apache
  become: true
  service:
    name: httpd
    state: started
    enabled: true

- name: Cleanup html folder
  become: true
  file:
    path: /var/www/html/html
    state: absent
```

![](images/vi-main.png)
![](images/main.png)

---

## 📌 UAT Assignment

```yaml
---
- hosts: uat-webservers
  roles:
    - webserver
```

![](images/vi-uat-webserver.png)
![](images/uat-webserver.png)

---

# 🌐 Inventory (UAT)

```ini
[uat-webservers]
<Web1-UAT-IP> ansible_ssh_user=ec2-user
<Web2-UAT-IP> ansible_ssh_user=ec2-user
```

![](images/new.png)
![](images/inventory-uat.png)

---

# 🚀 Deployment Steps

## ▶️ Run Playbook

```bash
ansible-playbook -i inventory/uat.yml site.yml
```

![](images/play.png)

---

## 🌐 Verify Web Access

```bash
http://<Web1-UAT-IP>/index.php
http://<Web2-UAT-IP>/index.php
```

![](images/browse.png)

---

# ✅ Expected Outcome

* UAT servers configured automatically
* Apache installed and running
* Tooling application deployed
* CI/CD pipeline executes successfully


