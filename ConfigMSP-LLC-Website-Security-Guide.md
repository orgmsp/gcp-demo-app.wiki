# 🔒 ConfigMSP LLC Website Security Guide
## Step-by-Step Procedures & Commands

Here's a comprehensive security hardening guide for your ConfigMSP LLC website:

---

## **Phase 1: Infrastructure & Server Security**

### **1.1 Enable HTTPS with SSL Certificate**

```bash
# Install Certbot (Let's Encrypt)
sudo apt update
sudo apt install certbot python3-certbot-nginx -y

# Obtain SSL certificate
sudo certbot --nginx -d configmsp.com -d www.configmsp.com

# Auto-renewal setup (already configured by certbot)
sudo certbot renew --dry-run
```

**Verify SSL:**
```bash
openssl s_client -connect configmsp.com:443 -servername configmsp.com | openssl x509 -noout -dates
```

---

### **1.2 Configure Web Server Security (Nginx)**

Create/edit `/etc/nginx/sites-available/configmsp.com`:

```nginx
server {
    listen 80;
    server_name configmsp.com www.configmsp.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name configmsp.com www.configmsp.com;
    
    ssl_certificate /etc/letsencrypt/live/configmsp.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/configmsp.com/privkey.pem;
    
    # SSL Security Settings
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256';
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    
    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
    
    # Content Security Policy
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com https://fonts.googleapis.com; style-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com https://fonts.googleapis.com https://fonts.gstatic.com; img-src 'self' data: https:; font-src 'self' https://fonts.gstatic.com; connect-src 'self'; frame-ancestors 'none';" always;
    
    # HSTS (HTTP Strict Transport Security)
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    
    root /var/www/configmsp;
    index index.html;
    
    # Rate Limiting
    limit_req_zone $binary_remote_addr zone=perip:10m rate=10r/s;
    limit_req zone=perip burst=20 nodelay;
    
    location / {
        try_files $uri $uri/ =404;
        
        # Block sensitive files
        location ~* \.(env|git|htaccess|htpasswd|bak|config|log|sh|sql|swp|dist)$ {
            deny all;
        }
        
        # Disable directory listing
        autoindex off;
    }
    
    # Block common exploits
    location ~* (\.php$|\.aspx$|\.jsp$) {
        deny all;
    }
}
```

**Apply configuration:**
```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

### **1.3 Configure Firewall (UFW)**

```bash
# Install UFW
sudo apt install ufw -y

# Allow essential ports only
sudo ufw allow 22/tcp          # SSH
sudo ufw allow 80/tcp          # HTTP (redirects to HTTPS)
sudo ufw allow 443/tcp         # HTTPS
sudo ufw allow 25/tcp          # SMTP (if needed)

# Deny everything else
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Enable firewall
sudo ufw enable

# Check status
sudo ufw status verbose
```

---

### **1.4 Secure SSH Access**

Edit `/etc/ssh/sshd_config`:

```bash
sudo nano /etc/ssh/sshd_config
```

Add/modify these settings:
```ini
Port 2222                    # Change from default port 22
PermitRootLogin no           # Disable root login
PasswordAuthentication no    # Use SSH keys only
PubkeyAuthentication yes
ChallengeResponseAuthentication no
UsePAM no
X11Forwarding no
AllowUsers yourusername      # Only allow specific users
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 0
```

**Generate SSH key (on your local machine):**
```bash
ssh-keygen -t ed25519 -C "your_email@configmsp.com"
cat ~/.ssh/id_ed25519.pub
```

**Add public key to server:**
```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
# Paste your public key here
chmod 600 ~/.ssh/authorized_keys
```

**Restart SSH:**
```bash
sudo systemctl restart sshd
```

**⚠️ IMPORTANT:** Keep your current SSH session open until you verify the new connection works!

---

## **Phase 2: Application Security**

### **2.1 Add Security Headers via .htaccess (if using Apache)**

Create `.htaccess` in your website root:

```apache
# Enable security headers
<IfModule mod_headers.c>
    # XSS Protection
    Header set X-XSS-Protection "1; mode=block"
    
    # Clickjacking Protection
    Header set X-Frame-Options "SAMEORIGIN"
    
    # MIME-sniffing Protection
    Header set X-Content-Type-Options "nosniff"
    
    # HSTS
    Header set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
    
    # Referrer Policy
    Header set Referrer-Policy "strict-origin-when-cross-origin"
    
    # Content Security Policy
    Header set Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com https://fonts.googleapis.com; style-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com https://fonts.googleapis.com https://fonts.gstatic.com; img-src 'self' data: https:; font-src 'self' https://fonts.gstatic.com; connect-src 'self';"
    
    # Permissions Policy
    Header set Permissions-Policy "geolocation=(), microphone=(), camera=()"
</IfModule>

# Disable server signature
ServerSignature Off

# Block access to sensitive files
<FilesMatch "\.(env|git|htaccess|htpasswd|bak|config|log|sh|sql|swp|dist)$">
    Order allow,deny
    Deny from all
</FilesMatch>

# Disable directory browsing
Options -Indexes

# Block common exploits
RewriteEngine On
RewriteCond %{QUERY_STRING} (<|>|'|%0A|%0D|%27|%3C|%3E|%00) [NC,OR]
RewriteCond %{QUERY_STRING} (\.\./|\.\.) [NC,OR]
RewriteCond %{QUERY_STRING} (union|select|insert|drop|delete|update|cast|convert) [NC]
RewriteRule ^(.*)$ - [F,L]
```

---

### **2.2 Secure Contact Form (Prevent Spam & Injection)**

Update your contact form JavaScript in `index.html`:

```javascript
// Add to your existing form submission handler
const inquiryForm = document.getElementById('inquiryForm');
if(inquiryForm) {
    inquiryForm.addEventListener('submit', function(e) {
        e.preventDefault();
        
        // Sanitize inputs
        const name = document.getElementById('name').value.trim();
        const email = document.getElementById('email').value.trim();
        const message = document.getElementById('message').value.trim();
        
        // Basic validation
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        if (!emailRegex.test(email)) {
            alert('Please enter a valid email address');
            return;
        }
        
        if (name.length < 2 || name.length > 100) {
            alert('Name must be between 2-100 characters');
            return;
        }
        
        if (message.length < 10 || message.length > 2000) {
            alert('Message must be between 10-2000 characters');
            return;
        }
        
        // Check for suspicious patterns
        const suspiciousPatterns = [
            /<script/i,
            /javascript:/i,
            /onerror=/i,
            /union\s+select/i,
            /sleep\(/i,
            /benchmark\(/i
        ];
        
        const allInputs = name + email + message;
        for (let pattern of suspiciousPatterns) {
            if (pattern.test(allInputs)) {
                alert('Suspicious content detected. Please remove special characters.');
                return;
            }
        }
        
        // Add CSRF token (generate this server-side in production)
        const csrfToken = generateCSRFToken(); // Implement this
        
        // Submit to backend (you'll need a server endpoint)
        submitFormToServer({
            name, email, message,
            'csrf-token': csrfToken,
            'timestamp': Date.now()
        });
    });
    
    function generateCSRFToken() {
        return Math.random().toString(36).substring(2) + Date.now().toString(36);
    }
    
    function submitFormToServer(data) {
        // In production, use a backend endpoint with proper validation
        // Example using Fetch API:
        fetch('https://your-backend-api.com/contact', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'X-CSRF-Token': data['csrf-token']
            },
            body: JSON.stringify(data)
        })
        .then(response => response.json())
        .then(result => {
            alert('Thank you! We will contact you within 24 hours.');
            inquiryForm.reset();
        })
        .catch(error => {
            console.error('Error:', error);
            alert('An error occurred. Please try again or email us directly.');
        });
    }
}
```

---

### **2.3 Add robots.txt**

Create `robots.txt` in your website root:

```txt
User-agent: *
Disallow: /admin/
Disallow: /wp-admin/
Disallow: /cgi-bin/
Disallow: /tmp/
Disallow: /*.env$
Disallow: /*.log$
Disallow: /*.bak$
Disallow: /*.config$

Sitemap: https://configmsp.com/sitemap.xml
```

---

### **2.4 Create sitemap.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
    <url>
        <loc>https://configmsp.com/</loc>
        <changefreq>weekly</changefreq>
        <priority>1.0</priority>
    </url>
    <url>
        <loc>https://configmsp.com/#services</loc>
        <changefreq>monthly</changefreq>
        <priority>0.8</priority>
    </url>
    <url>
        <loc>https://configmsp.com/#contact</loc>
        <changefreq>monthly</changefreq>
        <priority>0.9</priority>
    </url>
</urlset>
```

---

## **Phase 3: Monitoring & Protection**

### **3.1 Install Fail2Ban (Brute Force Protection)**

```bash
# Install Fail2Ban
sudo apt install fail2ban -y

# Create custom jail configuration
sudo nano /etc/fail2ban/jail.local
```

Add:
```ini
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 3

[sshd]
enabled = true
port = 2222
logpath = %(sshd_log)s
maxretry = 3

[nginx-http-auth]
enabled = true
port = http,https
logpath = %(nginx_error_log)s

[nginx-botsearch]
enabled = true
port = http,https
logpath = %(nginx_error_log)s
maxretry = 2

[nginx-bad-request]
enabled = true
port = http,https
logpath = %(nginx_access_log)s
maxretry = 5
```

**Start Fail2Ban:**
```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
sudo systemctl status fail2ban
```

**Check banned IPs:**
```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

---

### **3.2 Install and Configure ModSecurity (Web Application Firewall)**

```bash
# Install ModSecurity for Nginx
sudo apt install libapache2-mod-security2 -y  # For Apache
# OR for Nginx:
sudo apt install libnginx-mod-security -y

# Download OWASP Core Rule Set
cd /etc/nginx
sudo git clone https://github.com/coreruleset/coreruleset
sudo mv coreruleset owasp-crs
sudo mv owasp-crs/crs-setup.conf.example owasp-crs/crs-setup.conf

# Configure Nginx to use ModSecurity
sudo nano /etc/nginx/nginx.conf
```

Add inside `http` block:
```nginx
modsecurity on;
modsecurity_rules_file /etc/nginx/modsec/main.conf;
```

Create `/etc/nginx/modsec/main.conf`:
```nginx
Include /etc/nginx/owasp-crs/crs-setup.conf
Include /etc/nginx/owasp-crs/rules/*.conf
```

**Restart Nginx:**
```bash
sudo nginx -t
sudo systemctl restart nginx
```

---

### **3.3 Set Up Log Monitoring**

```bash
# Install logwatch for automated log analysis
sudo apt install logwatch -y

# Configure logwatch
sudo nano /etc/logwatch/conf/logwatch.conf
```

Set:
```ini
Output = mail
Format = html
MailTo = your-email@configmsp.com
MailFrom = logwatch@configmsp.com
Range = yesterday
Detail = High
```

**Test logwatch:**
```bash
sudo logwatch --output mail --mailto your-email@configmsp.com --detail high
```

---

### **3.4 Install ClamAV (Malware Scanner)**

```bash
# Install ClamAV
sudo apt install clamav clamav-daemon -y

# Update virus definitions
sudo freshclam

# Scan website directory
sudo clamscan -r /var/www/configmsp --bell -i

# Schedule daily scans
sudo crontab -e
```

Add:
```bash
0 2 * * * clamscan -r /var/www/configmsp --log=/var/log/clamav/scan.log
```

---

## **Phase 4: Regular Maintenance**

### **4.1 Automated Security Updates**

```bash
# Install unattended-upgrades
sudo apt install unattended-upgrades -y

# Configure
sudo dpkg-reconfigure -plow unattended-upgrades

# Or manually edit:
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

Ensure these lines are present:
```conf
Unattended-Upgrade::Allowed-Origins {
    "${distro_id}:${distro_codename}";
    "${distro_id}:${distro_codename}-security";
    "${distro_id}ESMApps:${distro_codename}-apps-security";
    "${distro_id}ESM:${distro_codename}-infra-security";
};

Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "02:00";
```

**Enable:**
```bash
sudo systemctl enable unattended-upgrades
sudo systemctl start unattended-upgrades
```

---

### **4.2 Create Backup Script**

Create `/usr/local/bin/backup-website.sh`:

```bash
#!/bin/bash

# ConfigMSP Website Backup Script
BACKUP_DIR="/backups/configmsp"
DATE=$(date +%Y%m%d_%H%M%S)
WEBSITE_DIR="/var/www/configmsp"
DB_NAME="configmsp_db"  # If you have a database

# Create backup directory
mkdir -p $BACKUP_DIR

# Backup website files
tar -czf $BACKUP_DIR/website_$DATE.tar.gz $WEBSITE_DIR

# Backup database (if applicable)
# mysqldump -u root -p'yourpassword' $DB_NAME | gzip > $BACKUP_DIR/database_$DATE.sql.gz

# Delete backups older than 30 days
find $BACKUP_DIR -type f -mtime +30 -delete

# Send notification
echo "Backup completed: $BACKUP_DIR/website_$DATE.tar.gz" | mail -s "ConfigMSP Backup Complete" your-email@configmsp.com
```

**Make executable and schedule:**
```bash
sudo chmod +x /usr/local/bin/backup-website.sh

# Schedule daily backups at 2 AM
sudo crontab -e
```

Add:
```bash
0 2 * * * /usr/local/bin/backup-website.sh
```

---

### **4.3 Security Scanning Tools**

**Install and run security scanners:**

```bash
# Install Nikto (web server scanner)
sudo apt install nikto -y
nikto -h https://configmsp.com -ssl -output /tmp/nikto_scan.txt

# Install Nmap (network scanner)
sudo apt install nmap -y
nmap -sV -sC -p 80,443 configmsp.com

# Install Lynis (system audit tool)
sudo apt install lynis -y
sudo lynis audit system

# Install chkrootkit (rootkit detection)
sudo apt install chkrootkit -y
sudo chkrootkit

# Install rkhunter (rootkit hunter)
sudo apt install rkhunter -y
sudo rkhunter --update
sudo rkhunter --check
```

---

## **Phase 5: DNS & CDN Security**

### **5.1 Configure DNSSEC**

If using Cloudflare:
1. Login to Cloudflare dashboard
2. Select your domain
3. Go to **DNS** → **DNSSEC**
4. Click **Enable DNSSEC**
5. Copy the DS record and add it to your domain registrar

---

### **5.2 Set Up Cloudflare (Recommended)**

**Benefits:**
- DDoS protection
- Web Application Firewall (WAF)
- CDN caching
- SSL termination
- Bot protection

**Setup:**
1. Sign up at cloudflare.com
2. Add your domain
3. Update nameservers at your registrar
4. Configure SSL/TLS → Full (strict)
5. Enable WAF with OWASP rules
6. Enable Rate Limiting
7. Enable Bot Fight Mode

**Cloudflare Page Rules for ConfigMSP:**
```
URL Pattern: configmsp.com/*
Settings:
- Cache Level: Cache Everything
- Edge Cache TTL: 1 day
- Security Level: High
- SSL: Full (strict)
```

---

## **Phase 6: Verification & Testing**

### **6.1 Test Security Headers**

```bash
curl -I https://configmsp.com
```

Should see headers like:
```
strict-transport-security: max-age=63072000; includeSubDomains; preload
x-frame-options: SAMEORIGIN
x-content-type-options: nosniff
x-xss-protection: 1; mode=block
content-security-policy: default-src 'self'; ...
```

---

### **6.2 SSL Labs Test**

Visit: https://www.ssllabs.com/ssltest/
Enter: configmsp.com
Target grade: **A+**

---

### **6.3 Security Header Check**

Visit: https://securityheaders.com/
Enter: configmsp.com
Target grade: **A+**

---

### **6.4 Penetration Testing**

```bash
# Install OWASP ZAP
sudo apt install zaproxy -y

# Or use online tools:
# - https://pentest-tools.com/
# - https://www.netsparker.com/
# - https://www.acunetix.com/
```

---

## **Quick Security Checklist**

- [ ] HTTPS enabled with valid SSL certificate
- [ ] HSTS header configured
- [ ] Security headers implemented (XSS, X-Frame, CSP, etc.)
- [ ] Firewall configured (UFW)
- [ ] SSH secured (port changed, keys only)
- [ ] Fail2Ban installed and configured
- [ ] Regular backups scheduled
- [ ] Automatic security updates enabled
- [ ] ModSecurity/WAF configured
- [ ] Malware scanner installed (ClamAV)
- [ ] robots.txt and sitemap.xml created
- [ ] Contact form validated and sanitized
- [ ] CDN/Cloudflare configured
- [ ] DNSSEC enabled
- [ ] Security scans performed (Nikto, Nmap, Lynis)

---

## **Emergency Response Plan**

**If your site is compromised:**

```bash
# 1. Take site offline immediately
sudo systemctl stop nginx

# 2. Check for unauthorized users
cut -d: -f1 /etc/passwd

# 3. Check recent logins
last -a

# 4. Check running processes
ps aux --sort=-%cpu | head -20

# 5. Check network connections
netstat -tulpn

# 6. Restore from clean backup
tar -xzf /backups/configmsp/website_20260213_020000.tar.gz -C /var/www/

# 7. Change all passwords
sudo passwd yourusername

# 8. Update all software
sudo apt update && sudo apt upgrade -y

# 9. Review and patch vulnerability
# 10. Bring site back online
sudo systemctl start nginx
```

---

This comprehensive security guide will protect your ConfigMSP LLC website from common threats. Implement these steps in order, and your site will have enterprise-grade security! 🛡️