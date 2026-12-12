# Inner Flow - DigitalOcean Deployment Guide

This guide will help you deploy the Inner Flow WordPress website to a DigitalOcean droplet.

## Prerequisites

- DigitalOcean account
- SSH client (built-in on Windows 10+ or use PuTTY)
- Domain name (optional but recommended)
- Git installed on your local machine

## Step 1: Create a DigitalOcean Droplet

### 1.1 Create the Droplet

1. Log in to DigitalOcean and click **Create** → **Droplets**
2. Choose an image:
   - **Recommended**: Ubuntu 22.04 x64 (LTS)
   - Minimum 2GB RAM for WordPress
3. Choose a basic plan (start with $5-6/month)
4. Select a data center region closest to your users
5. Under "Authentication", choose **SSH key** (recommended) or Password
6. Click **Create Droplet**

### 1.2 Add SSH Key (if using key authentication)

If you haven't created an SSH key, run on your local machine:

```powershell
# Generate SSH key (Windows PowerShell)
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\id_innerflow"

# Show the public key
cat "$env:USERPROFILE\.ssh\id_innerflow.pub"
```

Copy the output and add it to DigitalOcean when creating the droplet.

## Step 2: Initial Server Setup

### 2.1 Connect to Your Droplet

```powershell
# From Windows PowerShell
ssh -i "C:\Users\Danie\.ssh\id_innerflow" root@YOUR_DROPLET_IP
```

Replace `YOUR_DROPLET_IP` with your actual droplet IP address.

### 2.2 Initial Security Updates

```bash
# Update system packages
apt update
apt upgrade -y

# Install essential tools
apt install -y curl wget git vim unzip
```

### 2.3 Create a Non-Root User (Recommended)

```bash
# Create new user
adduser wordpress_user

# Add user to sudo group
usermod -aG sudo wordpress_user

# Switch to new user
su - wordpress_user
```

## Step 3: Install Web Server Stack

Choose one of the following options:

### Option A: Using Docker (Recommended - Same as Local Setup)

#### 3A.1 Install Docker

```bash
sudo apt install -y docker.io docker-compose
sudo usermod -aG docker $USER
newgrp docker
```

#### 3A.2 Get Project From GitHub (Recommended)

```bash
# On droplet - install GitHub CLI
sudo apt update
sudo apt install -y gh

# Authenticate (follow the prompts)
gh auth login

# Clone with GitHub CLI
cd ~
gh repo clone YOUR_USERNAME/YOUR_REPO inner-flow
cd inner-flow
```

**If you prefer manual upload**, you can still use SCP to copy `docker-compose.yml` and `wp-content/`.

#### 3A.3 Configure Reverse Proxy (HTTPS & Port 80/443)

Before starting Docker, configure Caddy for your domain or IP:

**Option 1: Using a Domain (Recommended - Auto HTTPS)**

```bash
# Edit Caddyfile
nano Caddyfile

# Replace YOUR_DOMAIN.com with your actual domain (both occurrences)
# Example: innerflow.com
```

**Option 2: Using IP Address Only (Testing)**

```bash
# Use the IP-only config
cp Caddyfile.ip Caddyfile

# The IP (2.204.238.221) is already configured
```

#### 3A.4 Start Services

```bash
# On droplet
cd ~/inner-flow
docker-compose up -d

# Verify services are running
docker ps

# Check Caddy logs if needed
docker logs inner-flow-caddy
```

**Access Points:**
- **With Domain**: `https://YOUR_DOMAIN.com` (automatic HTTPS)
- **With IP**: `http://YOUR_DROPLET_IP` (port 80)
- phpMyAdmin: Set up subdomain in Caddyfile (see comments)

---

### Option B: Manual Installation (LAMP Stack)

If you prefer traditional server setup without Docker:

#### 3B.1 Install Apache, MySQL, PHP

```bash
# Install Apache
sudo apt install -y apache2

# Install MySQL
sudo apt install -y mysql-server

# Install PHP 8.1
sudo apt install -y php8.1 php8.1-mysql php8.1-curl php8.1-gd \
  php8.1-json php8.1-mbstring php8.1-xml php8.1-zip php8.1-fpm

# Enable required Apache modules
sudo a2enmod rewrite
sudo a2enmod php8.1
sudo systemctl restart apache2
```

#### 3B.2 Secure MySQL

```bash
sudo mysql_secure_installation
```

Follow the prompts to:
- Set root password
- Remove anonymous users
- Disable remote root login
- Remove test databases

#### 3B.3 Create WordPress Database

```bash
sudo mysql -u root -p

# In MySQL shell, run:
CREATE DATABASE inner_flow;
CREATE USER 'wordpress'@'localhost' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON inner_flow.* TO 'wordpress'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### 3B.4 Upload Project Files

```powershell
# From local machine
scp -i "C:\Users\Danie\.ssh\id_innerflow" -r `
  "c:\Users\Danie\projects\inner-flow" `
  wordpress_user@YOUR_DROPLET_IP:/var/www/

# Change directory name
ssh -i "C:\Users\Danie\.ssh\id_innerflow" wordpress_user@YOUR_DROPLET_IP `
  "sudo mv /var/www/inner-flow /var/www/html"
```

#### 3B.5 Set Permissions

```bash
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
sudo chmod 644 /var/www/html/wp-config.php
```

#### 3B.6 Configure Apache

Create `/etc/apache2/sites-available/wordpress.conf`:

```bash
sudo tee /etc/apache2/sites-available/wordpress.conf > /dev/null << EOF
<VirtualHost *:80>
    ServerName YOUR_DOMAIN.com
    ServerAlias www.YOUR_DOMAIN.com
    DocumentRoot /var/www/html

    <Directory /var/www/html>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog \${APACHE_LOG_DIR}/error.log
    CustomLog \${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
EOF

# Enable site and disable default
sudo a2dissite 000-default
sudo a2ensite wordpress
sudo apache2ctl configtest
sudo systemctl restart apache2
```

#### 3B.7 Configure WordPress

```bash
cd /var/www/html
sudo cp wp-config-sample.php wp-config.php
sudo nano wp-config.php
```

Edit these lines:
```php
define('DB_NAME', 'inner_flow');
define('DB_USER', 'wordpress');
define('DB_PASSWORD', 'your_secure_password');
define('DB_HOST', 'localhost');
```

**Access Point:**
- WordPress: `http://YOUR_DOMAIN.com` (or `http://YOUR_DROPLET_IP`)

---

## Step 4: Configure Firewall (Important!)

### 4.1 Allow HTTP/HTTPS Traffic

```bash
# Allow web traffic
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow SSH (if not already allowed)
sudo ufw allow 22/tcp

# Enable firewall
sudo ufw enable

# Check status
sudo ufw status
```

### 4.2 DigitalOcean Firewall (Optional but Recommended)

1. Go to **Networking > Firewalls** in DigitalOcean
2. Create new firewall with these inbound rules:
   - SSH (22) - Your IP or all
   - HTTP (80) - All IPv4, All IPv6
   - HTTPS (443) - All IPv4, All IPv6
3. Apply to your droplet

---

## Step 5: SSL Certificate (HTTPS)

**For Docker Setup:** Caddy handles SSL automatically when you use a domain! No manual setup needed.

**For LAMP Setup:**

### 5.1 Install Certbot

```bash
sudo apt install -y certbot python3-certbot-apache
```

### 5.2 Get Free SSL Certificate

```bash
sudo certbot --apache -d YOUR_DOMAIN.com -d www.YOUR_DOMAIN.com

# Follow prompts to:
# - Enter email
# - Agree to terms
# - Redirect HTTP to HTTPS
```

### 5.3 Auto-Renewal

```bash
sudo systemctl enable certbot.timer
sudo systemctl start certbot.timer
```

## Step 6: Configure WordPress

### 6.1 Initial Setup

1. Visit `https://YOUR_DOMAIN.com` (Docker with domain) or `http://YOUR_DROPLET_IP` (Docker with IP) or `http://YOUR_DOMAIN.com` (LAMP)
2. Follow WordPress installation wizard:
   - Site title: "Inner Flow"
   - Admin username: (create strong username)
   - Admin password: (create strong password)
   - Admin email: (your email)

### 6.2 Activate Theme and Plugin

1. Go to **Appearance > Themes** → Activate "Inner Flow"
2. Go to **Plugins** → Activate "Inner Flow Hiking Events"

### 6.3 Install Required Plugins

1. Go to **Plugins > Add New**
2. Search and install:
   - **Polylang** (Multilingual support)
   - **Nextend Social Login** (Google OAuth)
3. Activate both plugins

### 6.4 Configure Languages

1. Go to **Languages** in WordPress admin
2. Add Portuguese (pt_BR) and English (en_US)
3. Set default language

### 6.5 Configure Google Maps API

1. Get API key from [Google Cloud Console](https://console.cloud.google.com/)
2. Edit theme: **Appearance > Theme File Editor**
3. Open `functions.php` in "Inner Flow" theme
4. Replace `YOUR_API_KEY` with your actual key
5. Enable these APIs in Google Cloud:
   - Maps JavaScript API
   - Places API
   - Geocoding API

### 6.6 Configure Google OAuth

1. Set up OAuth in [Google Cloud Console](https://console.cloud.google.com/)
2. Go to **Nextend Social Login** settings
3. Enter Google OAuth credentials:
   - Client ID
   - Client Secret
   - Redirect URI: `http://YOUR_DOMAIN.com/`

## Step 7: Backup and Maintenance

### 7.1 Setup Automated Backups

```bash
# For Docker - backup volumes
docker volume create inner-flow-backup

# Monthly backup script
sudo tee /usr/local/bin/backup-innerflow.sh > /dev/null << 'EOF'
#!/bin/bash
BACKUP_DIR="/backups/inner-flow"
mkdir -p $BACKUP_DIR

# Backup database
docker exec inner-flow-mysql mysqldump -u wordpress -pwordpress inner_flow | \
  gzip > $BACKUP_DIR/database-$(date +%Y%m%d).sql.gz

# Backup WordPress files
tar -czf $BACKUP_DIR/wordpress-$(date +%Y%m%d).tar.gz /var/lib/docker/volumes/inner-flow_wordpress_data/_data/

# Keep only last 30 days
find $BACKUP_DIR -name "*.gz" -mtime +30 -delete

echo "Backup completed at $(date)"
EOF

chmod +x /usr/local/bin/backup-innerflow.sh

# Schedule daily backups
sudo crontab -e
# Add: 2 0 * * * /usr/local/bin/backup-innerflow.sh
```

### 7.2 Monitor Resources

```bash
# Check disk usage
df -h

# Check memory
free -h

# Check docker containers
docker ps

# View logs
docker logs inner-flow-wordpress
```

## Step 8: Connect Custom Domain (Optional)

### 8.1 Update DNS Records

1. Go to your domain registrar
2. Add/Edit DNS A record:
   - Name: `@` (or leave blank)
   - Type: A
   - Value: YOUR_DROPLET_IP
3. For www subdomain:
   - Name: `www`
   - Type: CNAME
   - Value: `YOUR_DOMAIN.com`

4. Wait 24-48 hours for DNS propagation

### 8.2 Update WordPress Settings

1. Go to **Settings > General**
2. Update "WordPress Address" and "Site Address" to your domain
3. Save changes

## Troubleshooting

### Docker Issues

```bash
# Check service status
docker-compose ps

# View logs
docker-compose logs -f wordpress

# Restart services
docker-compose restart

# Full restart
docker-compose down
docker-compose up -d
```

### WordPress Not Loading

1. Check file permissions:
   ```bash
   sudo chown -R www-data:www-data /var/www/html
   ```

2. Check wp-config.php database credentials

3. Enable WordPress debug:
   ```php
   define('WP_DEBUG', true);
   define('WP_DEBUG_LOG', true);
   define('WP_DEBUG_DISPLAY', false);
   ```

4. Check logs:
   ```bash
   tail -f /var/www/html/wp-content/debug.log
   ```

### Database Connection Issues

```bash
# For Docker, test connection
docker exec inner-flow-wordpress mysql -h db -u wordpress -pwordpress -e "SELECT 1"

# For LAMP, test connection
mysql -u wordpress -p -h localhost
```

### Memory Issues

If you get "Allowed memory exhausted" error:

```bash
# Edit wp-config.php (Docker setup requires exec)
docker exec inner-flow-wordpress bash -c 'echo "define('\''WP_MEMORY_LIMIT'\'', '\''256M'\'');" >> /var/www/html/wp-config.php'
```

## Performance Optimization

### Enable Caching Plugin

1. Install **WP Super Cache** or **W3 Total Cache**
2. Configure caching rules
3. Monitor site performance

### Optimize Images

Use **Smush** or **Imagify** plugins to compress images

### Database Optimization

1. Install **Optimole** or **Database Cleaner**
2. Run regular optimization

## Additional Resources

- [DigitalOcean WordPress Deployment](https://docs.digitalocean.com/products/app-platform/)
- [WordPress.org Security](https://wordpress.org/support/article/hardening-wordpress/)
- [Google Cloud Console](https://console.cloud.google.com/)
- [Certbot Documentation](https://certbot.eff.org/)

## Quick Reference - Docker Commands

```bash
# View all containers
docker ps -a

# View logs
docker logs inner-flow-wordpress

# Access database shell
docker exec -it inner-flow-mysql mysql -u wordpress -pwordpress

# Access WordPress shell
docker exec -it inner-flow-wordpress bash

# Backup database
docker exec inner-flow-mysql mysqldump -u wordpress -pwordpress inner_flow > backup.sql

# Restore database
docker exec -i inner-flow-mysql mysql -u wordpress -pwordpress inner_flow < backup.sql

# Update WordPress
docker-compose up -d  # (pulls latest WordPress image)
```

## Support

For issues or questions about Inner Flow customization, refer to the custom theme and plugin documentation in:
- `wp-content/themes/inner-flow/`
- `wp-content/plugins/inner-flow-events/`
