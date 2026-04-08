# LAMP Stack Implementation on AWS EC2

## 📌 Project Overview

This project demonstrates the implementation of a **LAMP stack** (Linux, Apache, MySQL, PHP) on an AWS EC2 instance.

The goal was to:

- Provision a cloud server
- Configure a web server
- Install and secure a database
- Enable dynamic content using PHP
- Serve a custom website using Apache Virtual Host

---

## 🧱 Tech Stack

- **Linux:** Ubuntu 22.04 (AWS EC2)
- **Web Server:** Apache2
- **Database:** MySQL
- **Backend Language:** PHP
- **Cloud Provider:** AWS EC2

---

## ⚙️ Step 1: Provisioning EC2 Instance

- Created an EC2 instance (t2.micro)
- Selected Ubuntu Server
- Connected via SSH using `.pem` key

📸 Screenshot:
![EC2 Connection](./images/whoami.png)

---

## 🔄 Step 2: System Update

Updated package list and upgraded system:

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 🌐 Step 3: Install Apache

```bash
sudo apt install apache2 -y
```

Verified Apache status:

```bash
sudo systemctl status apache2
```

📸 Screenshots:

![Apache Status](./images/apache.png)
![Apache via Curl](./images/apache-curl.png)
![Apache Web Page](./images/apache-web.png)

---

## 🛢️ Step 4: Install MySQL

```bash
sudo apt install mysql-server -y
```

Secured installation:

```bash
sudo mysql_secure_installation
```

Logged into MySQL:

```bash
sudo mysql -p
```

📸 Screenshots:

![MySQL Installation](./images/mysql-server.png)
![MySQL Secure Setup](./images/mysql-secure.png)
![MySQL Login Success](./images/mysql-login-success.png)

---

## 🐘 Step 5: Install PHP

```bash
sudo apt install php libapache2-mod-php php-mysql -y
```

Verified PHP version:

```bash
php -v
```

📸 Screenshot:

![PHP Installation](./images/php-installation.png)

---

## 🌍 Step 6: Configure Virtual Host

Created custom project directory:

```bash
sudo mkdir /var/www/projectlamp
sudo chown -R $USER:$USER /var/www/projectlamp
```

Created test page:

```bash
nano /var/www/projectlamp/index.html
```

Configured Apache Virtual Host:

```bash
sudo nano /etc/apache2/sites-available/projectlamp.conf
```

Enabled site and disabled default:

```bash
sudo a2ensite projectlamp
sudo a2dissite 000-default
sudo systemctl reload apache2
```

📸 Screenshot:

![Virtual Host Working](./images/virtual-host.png)

---

## 🧪 Step 7: Enable PHP Processing

Created PHP test file:

```bash
echo "<?php phpinfo(); ?>" > /var/www/projectlamp/index.php
```

Removed HTML file:

```bash
rm /var/www/projectlamp/index.html
```

Verified PHP works in browser.

📸 Screenshot:

![PHP Working](./images/php-success.png)

---

## ⚠️ Challenges & Troubleshooting

### 1. Apache Showing Default Page

- Issue: Custom page not loading
- Cause: Default Apache site still enabled
- Fix:

  ```bash
  sudo a2dissite 000-default
  sudo systemctl reload apache2
  ```

---

### 2. PHP Page Showing Blank

- Issue: `phpinfo()` returned blank page
- Cause: Browser caching + testing confusion
- Fix:
  - Verified PHP with `echo`
  - Replaced file content properly
  - Used incognito / forced refresh

---

### 3. Major Issue — ISP Blocking (GLO Network)

This was the most interesting issue.

- The site was working perfectly on the server
- But browser kept showing old or blank content
- Even GitHub images sometimes failed to load

💡 Root Cause:

- Local ISP (GLO) was blocking or caching requests

✅ Fix:

- Used VPN → site loaded instantly
- Confirmed issue was network-related, not server-side

---

## 🧠 Key Learnings

- Apache serves the **first enabled site**, not necessarily your custom one
- Browser caching can completely mislead debugging
- Always verify using:
  - Incognito mode
  - Different network / VPN

- Not every issue is from your code — sometimes it's the network

---

## 🎯 Final Result

Successfully deployed a working LAMP stack with:

- Apache serving custom site
- MySQL secured and accessible
- PHP processing dynamic content
- Virtual Host configured properly

---

## 🙌 Conclusion

This project provided hands-on experience with:

- Linux server management
- Web server configuration
- Database setup and security
- Real-world debugging scenarios

It also highlighted the importance of patience and proper troubleshooting in DevOps workflows.
