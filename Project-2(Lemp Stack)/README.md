# 🚀 LEMP Stack Deployment on AWS EC2 (Ubuntu 22.04)

## 📌 Overview

This project demonstrates the deployment of a **LEMP stack** (Linux, NGINX, MySQL, PHP) on an AWS EC2 Ubuntu server. The goal is to build a fully functional web environment capable of serving dynamic PHP applications connected to a MySQL database.

The implementation follows best practices for server setup, service configuration, and backend integration.

---

## 🧱 Tech Stack

- **Operating System:** Ubuntu Server 22.04 (AWS EC2)
- **Web Server:** NGINX
- **Database:** MySQL
- **Backend Language:** PHP (PHP-FPM)
- **Protocol:** HTTP (Port 80)

---

## 🏗️ Architecture

```

User (Browser)
↓
NGINX (Web Server)
↓
PHP-FPM (PHP Processor)
↓
MySQL (Database)

```

### 🔁 Request Flow

1. The user sends a request via a browser.
2. NGINX receives the request on port 80.
3. Static files are served directly by NGINX.
4. PHP requests are forwarded to PHP-FPM.
5. PHP-FPM executes the script and interacts with MySQL if needed.
6. The response is returned to the user via NGINX.

---

## ☁️ Infrastructure Setup

- EC2 instance launched on AWS (Ubuntu 22.04 LTS)
- Security Group configured to allow:
  - Port 22 (SSH)
  - Port 80 (HTTP)
- SSH access used for remote server management

---

## 👤 Linux User Configuration

A dedicated non-root user was created for system administration:

```bash
sudo adduser oluwaseg
sudo usermod -aG sudo oluwaseg
```

This ensures safer system operations by avoiding direct root usage.

---

## 🌐 NGINX Installation & Verification

### Installation:

```bash
sudo apt update
sudo apt install nginx -y
```

### Service Status:

```bash
sudo systemctl status nginx
```

📸 NGINX Default Page:

![NGINX Default Page](images/default-nginx-page.png)

---

## 🗄️ MySQL Installation & Configuration

### Installation:

```bash
sudo apt install mysql-server -y
```

### Security Setup:

```bash
sudo mysql_secure_installation
```

### Service Status:

```bash
sudo systemctl status mysql
```

📸 MySQL Status:

![MySQL Status](images/mysql-status.png)

---

## 🐘 PHP Installation

### Installation:

```bash
sudo apt install php-fpm php-mysql -y
```

### Version Check:

```bash
php -v
```

📸 PHP Version:

![PHP Version](images/php-version.png)

---

## ⚙️ NGINX Configuration for PHP

- Created a custom server block:
  - Root directory: `/var/www/projectLEMP`
  - Configured PHP processing via PHP-FPM socket

- Enabled the site and disabled the default NGINX configuration

---

## 🧪 PHP Test Page

Created a test PHP file to verify PHP processing:

```php
<?php
phpinfo();
```

📸 PHP Info Page:

![PHP Info Page](images/php-info-page.png)

---

## 🗃️ Database Setup

- Created database: `example_database`
- Created user: `example_user`
- Granted privileges to the user on the database
- Created a table: `todo_list`
- Inserted sample records

---

## 🔗 PHP + MySQL Integration

A PHP script (`todo_list.php`) was created to:

- Connect to MySQL using PDO
- Query the database
- Display results dynamically in the browser

📸 Todo List Output:

![Todo List Page](images/todo-list-page.png)

---

## 📊 Architecture Diagram

The diagram below illustrates how components interact within the LEMP stack:

![LEMP Architecture](images/architecture-diagram.png)

---

## ✅ Key Achievements

- Successfully deployed a full LEMP stack on AWS EC2
- Configured NGINX to serve both static and dynamic content
- Integrated PHP with MySQL using PHP-FPM
- Established secure Linux user management
- Built a working database-driven PHP application

---

## 🧠 Key Learnings

- Linux server administration fundamentals
- NGINX server block configuration
- PHP-FPM request handling
- MySQL database creation and user privilege management
- Backend-to-database integration using PHP (PDO)
- AWS EC2 deployment and security group configuration

---

## 📂 Repository Structure

```
Project-2(LEMP Stack)/
│
├── images/
│   ├── default-nginx-page.png
│   ├── mysql-status.png
│   ├── nginx-status.png
│   ├── php-info-page.png
│   ├── php-version.png
│   ├── todo-list-page.png
│   └── architecture-diagram.png
│
└── README.md
```

---

## 👨‍💻 Author

This project was built as part of a DevOps/Cloud engineering learning path using AWS, Linux, and open-source web technologies.
