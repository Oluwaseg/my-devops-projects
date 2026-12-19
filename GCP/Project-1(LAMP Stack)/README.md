# Project 1: LAMP Stack Implementation on Google Cloud

A hands-on DevOps project focused on provisioning an Ubuntu virtual machine on Google Cloud and deploying a working LAMP stack (Linux, Apache, MySQL, and PHP).

The goal was to set up a web server, configure its database and PHP environment, and make a website accessible over the internet.

## Tech Stack

- **Cloud Provider:** Google Cloud Platform (GCP)
- **Compute:** Compute Engine
- **Operating System:** Ubuntu 24.04.5 LTS
- **Web Server:** Apache 2.4
- **Database:** MySQL 8.0
- **Server-side Language:** PHP 8.3.6
- **Machine Type:** e2-small
- **Region:** us-central1

## Implementation

### 1. Provisioning the VM

Created a Compute Engine virtual machine running Ubuntu 24.04.5 LTS.

Configured the instance to allow HTTP traffic and accessed it through Google Cloud's browser-based SSH terminal.

![VM environment and system update](images/01-vm-environment-and-system-update.png)

### 2. Installing and configuring Apache

Installed Apache and verified that the service was running.

![Apache service running](images/02-apache-service-running.png)

Tested the server locally using `curl` and then accessed it through its external IP address to confirm public connectivity.

![Apache public access](images/03-apache-public-access.png)

### 3. Installing and securing MySQL

Installed MySQL Server and ran `mysql_secure_installation` to apply basic security settings.

- Enabled password validation.
- Removed anonymous users.
- Disabled remote root login.
- Removed the default test database.
- Reloaded privilege tables.

Verified the installation by connecting locally and checking the MySQL version.

![MySQL service running](images/04-mysql-service-running.png)

![MySQL connection and version](images/05-mysql-connection-and-version.png)

### 4. Installing PHP

Installed PHP alongside Apache integration and the MySQL extension.

Verified PHP 8.3.6 and reloaded Apache to apply the integration.

![PHP version](images/06-php-version.png)

### 5. Configuring an Apache Virtual Host

Created a dedicated website directory at `/var/www/projectlamp` and configured an Apache Virtual Host to serve content from it.

Enabled the new site, disabled the default Apache site, and validated the configuration.

Created a custom HTML page and confirmed that it was accessible through the VM's external IP address.

![Apache Virtual Host test page](images/07-apache-virtual-host-test-page.png)

### 6. Testing PHP

Created a temporary PHP file using `phpinfo()` to verify that Apache could execute PHP scripts.

After discovering that Apache was prioritising `index.html` over `index.php`, updated the `DirectoryIndex` configuration to prioritise PHP files.

Confirmed that the PHP information page loaded successfully, then removed the temporary file to avoid exposing server configuration details.

![PHP and Apache integration](images/08-php-apache-integration.png)

## Challenges and Troubleshooting

A few issues came up during implementation:

- **Incorrect operating system image:** Changing the VM machine type after selecting Ubuntu caused the boot disk selection to reset to Debian 13. I noticed the mismatch, deleted the incorrect instance, recreated it, and verified the Ubuntu image before proceeding.
- **Missing text editor:** Nano was not installed on the VM, so I installed it before editing Apache configuration files.
- **Permission error when reloading Apache:** I initially ran the reload command without `sudo`. Running it with elevated privileges resolved the issue.
- **PHP page not loading:** Apache continued serving the HTML page even after creating `index.php`. I checked the directory contents and Apache module configuration, identified the incorrect `DirectoryIndex` priority, and corrected it.

## Verification

The following checks were completed successfully:

- Ubuntu version verified.
- Apache service running.
- Apache accessible locally and publicly.
- MySQL service running and local connection verified.
- PHP version verified.
- Apache Virtual Host enabled and configuration validated.
- Custom HTML page served successfully.
- PHP executed successfully through Apache.

## What I Learned

This project gave me practical experience with provisioning cloud infrastructure, administering an Ubuntu server, configuring Apache Virtual Hosts, securing a MySQL installation, and integrating PHP with Apache.

It also reinforced the importance of checking configuration files, understanding Linux permissions, and troubleshooting services instead of assuming an installation is working correctly.

---

**Project Status:** Completed