# Frappe Framework v16 & ERPNext v16 Installation Guide

A step-by-step guide to installing **Frappe Framework v16** and **ERPNext v16** on **Ubuntu 22.04 LTS**.

## 📌 Project Overview

This guide covers the installation and configuration of the required dependencies, Frappe Bench, Frappe Framework and ERPNext.

### Technologies Used

| Technology | Version / Purpose |
|---|---|
| Ubuntu | 22.04 LTS |
| Python | 3.14 |
| UV | Python version manager |
| Node.js | 24 |
| Redis | 6+ |
| MariaDB | 11.8 |
| Yarn | 1.22+ |
| pip | 25.3+ |
| Frappe Bench | CLI management tool |
| cron | Scheduled jobs and backups |

**PDF generation:** Frappe v16 uses Chromium. Bench can download it using `bench setup-chrome`. The older `wkhtmltopdf` installation step is not required by the current installation guide.

---

## 🛠️ Installation Steps

### 1. Install Python 3.14 Using UV

Frappe v16 requires Python 3.14 or later. We use UV to manage the Python installation.

**Install curl:**

```bash
sudo apt update
sudo apt install curl -y
```

**Install UV:**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Load environment:**

```bash
source ~/.bashrc
```

**Install Python 3.14:**

```bash
uv python install 3.14
```

**Verify:**

```bash
python3.14 --version
```

### 2. Install Git and System Dependencies

```bash
sudo apt-get install git curl build-essential pkg-config libffi-dev libssl-dev -y
```

**Verify:**

```bash
git --version
gcc --version
```

### 3. Install Python Development Dependencies

```bash
sudo apt-get install python3-dev -y
```

For Python 3.14, use the Python installation managed by UV when creating the Bench environment.

### 4. Install MariaDB 11.8

Install the required database packages:

```bash
sudo apt-get install software-properties-common -y
```

Install MariaDB from its configured official repository:

```bash
sudo apt-get install mariadb-server mariadb-client -y
```

Install database development libraries:

```bash
sudo apt-get install libmariadb-dev libmariadb-dev-compat -y
```

**Start and enable MariaDB:**

```bash
sudo systemctl enable mariadb
sudo systemctl start mariadb
```

**Verify:**

```bash
mariadb --version
```

> **Note:** Configure the MariaDB 11.8 repository before installation. Ubuntu 22.04's default repository may provide a different version.

### 5. Secure MariaDB Installation

```bash
sudo mariadb-secure-installation
```

Follow the prompts to:

- Configure root authentication.
- Remove anonymous users.
- Disable remote root login.
- Remove the test database.
- Reload privilege tables.

### 6. Configure MariaDB

Open the configuration file:

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

Add the following settings under the existing `[mysqld]` section:

```ini
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
```

Save the file using `Ctrl + O`, Enter and `Ctrl + X`.

**Restart MariaDB:**

```bash
sudo systemctl restart mariadb
```

**Check service status:**

```bash
sudo systemctl status mariadb
```

### 7. Install Redis

```bash
sudo apt-get install redis-server -y
```

Enable and start Redis:

```bash
sudo systemctl enable redis-server
sudo systemctl start redis-server
```

**Verify Redis:**

```bash
redis-cli ping
```

Expected output:

```text
PONG
```

### 8. Install Node.js 24 Using NVM

**Install NVM:**

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

**Load NVM:**

```bash
source ~/.bashrc
```

**Install Node.js 24:**

```bash
nvm install 24
```

**Set the default version:**

```bash
nvm use 24
nvm alias default 24
```

**Verify:**

```bash
node -v
npm -v
```

### 9. Install Yarn

```bash
npm install -g yarn
```

**Verify:**

```bash
yarn --version
```

### 10. Install Frappe Bench

Install Bench using UV:

```bash
uv tool install frappe-bench
```

**Verify:**

```bash
bench --version
```

---

## 🔍 Environment Verification

Before initializing Bench, verify that the required dependencies and services are available.

### 11. Create the Bash Verification Script

Create a file:

```bash
nano frappe_environment_check.sh
```

Paste the following script:

```bash
#!/bin/bash

echo "======================================"
echo "     FRAPPE V16 ENVIRONMENT CHECK"
echo "======================================"

check() {
    if eval "$2" >/dev/null 2>&1; then
        echo "[PASS] $1"
    else
        echo "[FAIL] $1"
    fi
}

echo ""
echo "---- SYSTEM TOOLS ----"

check "Git" "git --version"
check "Curl" "curl --version"
check "GCC Compiler" "gcc --version"
check "pkg-config" "pkg-config --version"

echo ""
echo "---- PYTHON 3.14 ----"

check "Python 3.14" "python3.14 --version"
check "Python Development Headers" "test -f /usr/include/python3.14/Python.h"
check "Python venv support" "python3.14 -m venv --help"

echo ""
echo "---- NVM / NODE / YARN ----"

export NVM_DIR="$HOME/.nvm"

if [ -s "$NVM_DIR/nvm.sh" ]; then
    source "$NVM_DIR/nvm.sh"
fi

check "NVM installed" "nvm --version"
check "Node.js 24" "node -v | grep -E '^v24\.'"
check "NPM" "npm --version"
check "Yarn" "yarn --version"

echo ""
echo "---- DATABASE ----"

check "MariaDB client" "mariadb --version"
check "MariaDB service" "systemctl is-active mariadb"

echo ""
echo "---- REDIS ----"

check "Redis server" "redis-server --version"
check "Redis service" "systemctl is-active redis-server"
check "Redis connection" "redis-cli ping | grep PONG"

echo ""
echo "---- DEVELOPMENT LIBRARIES ----"

check "libffi" "pkg-config --exists libffi"
check "OpenSSL" "pkg-config --exists openssl"
check "MariaDB/MySQL client" "pkg-config --exists mysqlclient || pkg-config --exists mariadb"

echo ""
echo "======================================"
echo "          CHECK COMPLETED"
echo "======================================"
```

**Save the file:**

- Press `Ctrl + O`.
- Press Enter.
- Press `Ctrl + X`.

**Make the script executable:**

```bash
chmod +x frappe_environment_check.sh
```

**Execute the script:**

```bash
./frappe_environment_check.sh
```

### Expected Output

```text
======================================
     FRAPPE V16 ENVIRONMENT CHECK
======================================

---- SYSTEM TOOLS ----
[PASS] Git
[PASS] Curl
[PASS] GCC Compiler
[PASS] pkg-config

---- PYTHON 3.14 ----
[PASS] Python 3.14
[PASS] Python Development Headers
[PASS] Python venv support

---- NVM / NODE / YARN ----
[PASS] NVM installed
[PASS] Node.js 24
[PASS] NPM
[PASS] Yarn

---- DATABASE ----
[PASS] MariaDB client
[PASS] MariaDB service

---- REDIS ----
[PASS] Redis server
[PASS] Redis service
[PASS] Redis connection

---- DEVELOPMENT LIBRARIES ----
[PASS] libffi
[PASS] OpenSSL
[PASS] MariaDB/MySQL client

======================================
          CHECK COMPLETED
======================================
```

> **Note:** A FAIL result does not necessarily mean the complete Frappe installation is broken. It indicates that the particular command or dependency check did not succeed. Review the failed component individually.

---

## 🚀 Frappe Framework Installation

### 12. Initialize Frappe Bench and Install Frappe v16

Initialize the Bench environment:

```bash
bench init frappe-bench --frappe-branch version-16 --python "$(uv python find 3.14)"
```

Navigate into the Bench directory:

```bash
cd frappe-bench/
```

This creates the Bench environment and downloads the Frappe Framework v16 code.

### 13. Create a New Frappe Site

Create a new site:

```bash
bench new-site synergy.in
```

Enter the database credentials and Administrator password when prompted.

**Add the site to the hosts file:**

```bash
bench --site synergy.in add-to-hosts
```

This allows you to access the local site using the hostname `synergy.in`.

---

## 📦 ERPNext Installation

### 14. Download ERPNext v16

Open another terminal and navigate to the Bench directory:

```bash
cd ~/frappe-bench
```

Download ERPNext v16:

```bash
bench get-app erpnext --branch version-16
```

### 15. Install ERPNext on the Site

```bash
bench --site synergy.in install-app erpnext
```

This installs ERPNext on the `synergy.in` site and prepares its application components and database structures.

---

## ▶️ Start the Development Server

Start the server from the Bench directory:

```bash
bench start
```

Open your browser:

```text
http://synergy.in:8000
```

Log in using the Administrator credentials created during site creation.

---

## 📋 Installation Summary

| Component | Purpose |
|---|---|
| Python | Backend programming language |
| UV | Python version management |
| Git | Source code management |
| MariaDB | Database storage |
| Redis | Caching and background jobs |
| Node.js | Frontend development runtime |
| Yarn | JavaScript package management |
| Bench | Frappe environment management |
| Frappe | Application framework |
| ERPNext | Business management application |

### Installation Flow

```text
Ubuntu 22.04 LTS
       |
       v
Install Python, Git and Dependencies
       |
       v
Install and Configure MariaDB
       |
       v
Install Redis
       |
       v
Install Node.js and Yarn
       |
       v
Install Frappe Bench
       |
       v
Run Environment Verification
       |
       v
Initialize Frappe v16
       |
       v
Create Site: synergy.in
       |
       v
Download and Install ERPNext v16
       |
       v
Start Development Server
       |
       v
Access ERPNext in Browser
```

## 🎯 Project Outcome

After completing this installation, you will have:

- Frappe Framework v16 installed.
- ERPNext v16 installed.
- MariaDB configured as the database.
- Redis running for caching and background jobs.
- A Frappe site named `synergy.in`.
- A local development environment accessible through your browser.

## 📚 Useful Resources

- [Frappe Framework Documentation](https://docs.frappe.io/framework)
- [ERPNext Documentation](https://docs.erpnext.com/)
- [Frappe GitHub Repository](https://github.com/frappe/frappe)
- [ERPNext GitHub Repository](https://github.com/frappe/erpnext)
- [UV Documentation](https://docs.astral.sh/uv/)

---

**Project:** Frappe Framework v16 & ERPNext v16 Installation  
**Environment:** Ubuntu 22.04 LTS  
**Site Name:** `synergy.in`
