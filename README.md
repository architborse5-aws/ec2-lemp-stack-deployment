# EC2 LEMP Stack Deployment

Deploying a LEMP stack (**L**inux + **E**nginx + **M**ySQL/MariaDB + **P**HP) on an AWS EC2 instance, with steps for both **Ubuntu Server 24.04 LTS** and **Amazon Linux 2023**.

## 📋 Overview

This project documents the end-to-end process of provisioning an EC2 instance and configuring it to serve PHP applications backed by a MySQL/MariaDB database, fronted by Nginx.

**Stack components:**
- **Linux** – Ubuntu 24.04 LTS or Amazon Linux 2023
- **Nginx** – web server / reverse proxy to PHP-FPM
- **MySQL / MariaDB** – relational database
- **PHP-FPM** – PHP processing via FastCGI

## 🧰 Prerequisites

- AWS account with EC2 access
- A key pair (`.pem`) for SSH access
- Basic familiarity with the Linux command line

## 🚀 Step 1: Launch the EC2 Instance

1. Go to **AWS Console → EC2 → Launch instance**.
2. Choose an AMI: `Ubuntu Server 24.04 LTS` or `Amazon Linux 2023`.
3. Select instance type: `t2.micro` or `t3.micro` (Free Tier eligible).
4. Create and download a new key pair (`.pem` file).
5. Configure the security group to allow:
   - SSH (port 22)
   - HTTP (port 80)
   - HTTPS (port 443)
6. Launch the instance and note its **Public IPv4 address**.

## 🔑 Step 2: Connect via SSH

```bash
chmod 400 mykey.pem

# Ubuntu
ssh -i mykey.pem ubuntu@<PUBLIC-IP>

# Amazon Linux
ssh -i mykey.pem ec2-user@<PUBLIC-IP>
```

---

## 🐧 Part A: Ubuntu Server 24.04 LTS

### 1. Update packages
```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Install and start Nginx
```bash
sudo apt install nginx -y
sudo systemctl enable --now nginx
```
Visit `http://<PUBLIC-IP>` — you should see the "Welcome to nginx!" page.

### 3. Install MySQL
```bash
sudo apt install mysql-server -y
sudo systemctl enable --now mysql
```

### 4. Install PHP-FPM and the MySQL extension
```bash
sudo apt install php-fpm php-mysql -y
php -v                      # note the PHP version, e.g. 8.3
ls /run/php/                # confirm the socket name, e.g. php8.3-fpm.sock
```

### 5. Configure Nginx to use PHP
```bash
sudo nano /etc/nginx/sites-available/default
```
Update/add the following (match your installed PHP version):
```nginx
index index.php index.html index.htm;

location ~ \.php$ {
    include snippets/fastcgi-php.conf;
    fastcgi_pass unix:/run/php/php8.5-fpm.sock;
}
```
```bash
sudo nginx -t                       # test config
sudo systemctl reload nginx
```

### 6. Test PHP
```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php
```
Visit `http://<PUBLIC-IP>/info.php`.

### 7. Test the PHP–MySQL connection
```bash
sudo mysql
```
```sql
CREATE DATABASE testdb;
CREATE USER 'testuser'@'localhost' IDENTIFIED BY 'StrongPass@123';
GRANT ALL ON testdb.* TO 'testuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
```bash
sudo nano /var/www/html/dbtest.php
```
```php
<?php
$conn = new mysqli("localhost", "testuser", "StrongPass@123", "testdb");
echo $conn->connect_error ? "Failed: ".$conn->connect_error : "DB Connected!";
?>
```

### 8. Cleanup
```bash
sudo rm /var/www/html/info.php
```
⚠️ Never leave `phpinfo()` publicly accessible — it exposes sensitive server configuration.

---

## 🅰️ Part B: Amazon Linux 2023

### 1. Update packages
```bash
sudo dnf update -y
```

### 2. Install and start Nginx
```bash
sudo dnf install nginx -y
sudo systemctl enable --now nginx
```

### 3. Install the database
Amazon Linux ships MariaDB (MySQL-compatible) in its default repos, not MySQL.
```bash
sudo dnf install mariadb105-server -y
sudo systemctl enable --now mariadb
sudo mysql_secure_installation
```

### 4. Install PHP-FPM and the MySQL extension
```bash
dnf list | grep php-fpm              # check available versions
sudo dnf install php8.2-fpm php8.2-mysqlnd -y
```

### 5. Make PHP-FPM run as the nginx user
```bash
sudo nano /etc/php-fpm.d/www.conf
```
Set:
```ini
user = nginx
group = nginx
listen = /run/php-fpm/www.sock
listen.owner = nginx
listen.group = nginx
```
```bash
sudo systemctl enable --now php-fpm
```

### 6. Configure Nginx
Edit `/etc/nginx/nginx.conf` and add this inside the `server { }` block if PHP isn't already handled:
```nginx
index index.php index.html;

location ~ \.php$ {
    fastcgi_pass unix:/run/php-fpm/www.sock;
    fastcgi_index index.php;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    include fastcgi_params;
}
```
```bash
sudo nginx -t
sudo systemctl restart nginx
```

### 7. Test PHP
The web root is `/usr/share/nginx/html`.
```bash
echo "<?php phpinfo(); ?>" | sudo tee /usr/share/nginx/html/info.php
```
Visit `http://<PUBLIC-IP>/info.php`, then create the database and user using the same SQL shown in **Part A, Step 7**.

---

## 🛡️ Security Notes

- Remove `info.php` / `dbtest.php` after testing — they expose server and credential information.
- Restrict the EC2 security group to only the ports you need.
- Use strong, unique database passwords (do not reuse the example `StrongPass@123`).
- Consider enabling HTTPS via Let's Encrypt/Certbot for production use.

## 📄 License

This project is open-sourced for educational purposes.

## 👤 Author

**Archit Anand Borse**
BCA Student | Cloud/DevOps Enthusiast
Nashik, Maharashtra, India
