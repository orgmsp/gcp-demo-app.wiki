# 🔒 Fixing Certbot SSL Certificate Setup for ConfigMSP LLC

This error occurs because **Certbot can't find a properly configured Nginx server block** with your domain name. Let's fix this systematically:

---

## ✅ Step-by-Step Solution

### **Step 1: Create Proper Nginx Server Configuration**

Create a new configuration file (don't edit default):

```bash
sudo nano /etc/nginx/sites-available/configmsp.com
```

Paste this **complete, production-ready configuration**:

```nginx
# HTTP - Redirect all traffic to HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name configmsp.com www.configmsp.com;
    
    # ACME Challenge for Certbot
    location /.well-known/acme-challenge/ {
        root /var/www/letsencrypt;
        default_type "text/plain";
    }
    
    # Redirect all HTTP to HTTPS
    location / {
        return 301 https://$host$request_uri;
    }
}

# HTTPS - Main server block
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name configmsp.com www.configmsp.com;
    
    # SSL Certificate Paths (will be populated by Certbot)
    ssl_certificate /etc/letsencrypt/live/configmsp.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/configmsp.com/privkey.pem;
    
    # SSL Security Settings
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    
    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
    
    # Content Security Policy (adjust based on your actual resources)
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com https://fonts.googleapis.com; style-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com https://fonts.googleapis.com https://fonts.gstatic.com; img-src 'self'  https: ; font-src 'self' https://fonts.gstatic.com data:; connect-src 'self'; frame-ancestors 'none';" always;
    
    # HSTS (HTTP Strict Transport Security)
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    
    # Root directory for your website
    root /var/www/configmsp;
    index index.html;
    
    # Rate Limiting (prevent brute force)
    limit_req_zone $binary_remote_addr zone=perip:10m rate=10r/s;
    limit_req zone=perip burst=20 nodelay;
    
    location / {
        try_files $uri $uri/ =404;
        
        # Apply rate limiting
        limit_req zone=perip burst=5;
        
        # Block sensitive files
        location ~* \.(env|git|htaccess|htpasswd|bak|config|log|sh|sql|swp|dist|md)$ {
            deny all;
            return 404;
        }
        
        # Disable directory listing
        autoindex off;
    }
    
    # Block common exploits
    location ~* (\.php$|\.aspx$|\.jsp$|\.cgi$) {
        deny all;
        return 403;
    }
    
    # Block suspicious query strings
    if ($args ~* "(eval\(|base64_|javascript:|vbscript:|onload\(|alert\()") {
        return 403;
    }
    
    # Logging
    access_log /var/log/nginx/configmsp.access.log;
    error_log /var/log/nginx/configmsp.error.log;
}
```

---

### **Step 2: Create Website Directory & Deploy Files**

```bash
# Create website directory
sudo mkdir -p /var/www/configmsp

# Set proper permissions
sudo chown -R $USER:$USER /var/www/configmsp
sudo chmod -R 755 /var/www/configmsp

# Copy your website files (from your current location)
cp -r /path/to/your/website/* /var/www/configmsp/

# Verify files exist
ls -la /var/www/configmsp/
# Should show: index.html  style.css  thank-you.html  (and any other assets)
```

---

### **Step 3: Create ACME Challenge Directory (Required for Certbot)**

```bash
sudo mkdir -p /var/www/letsencrypt/.well-known/acme-challenge
sudo chown -R www-www-data /var/www/letsencrypt
```

---

### **Step 4: Enable the Site Configuration**

```bash
# Create symlink to sites-enabled
sudo ln -s /etc/nginx/sites-available/configmsp.com /etc/nginx/sites-enabled/

# Remove default site if it exists (prevents conflicts)
sudo rm /etc/nginx/sites-enabled/default 2>/dev/null || true

# Test Nginx configuration syntax
sudo nginx -t

# Expected output:
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful
```

---

### **Step 5: Reload Nginx**

```bash
sudo systemctl reload nginx
```

---

### **Step 6: Obtain SSL Certificate (Manual Method - Most Reliable)**

Since automatic detection failed, use the **webroot plugin** method:

```bash
sudo certbot certonly --webroot \
  -w /var/www/letsencrypt \
  -d configmsp.com \
  -d www.configmsp.com \
  --email your-email@example.com \
  --non-interactive \
  --agree-tos \
  --no-eff-email
```

> ⚠️ **Replace `your-email@example.com`** with your actual email address for certificate renewal notifications.

**Expected success output:**
```
Congratulations! Your certificate and chain have been saved at:
/etc/letsencrypt/live/configmsp.com/fullchain.pem
Your key file has been saved at:
/etc/letsencrypt/live/configmsp.com/privkey.pem
```

---

### **Step 7: Update Nginx to Use SSL Certificates**

Your configuration already has the correct paths. Just reload Nginx:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

### **Step 8: Verify SSL Installation**

```bash
# Check certificate details
sudo openssl x509 -in /etc/letsencrypt/live/configmsp.com/cert.pem -text -noout | grep -E "Subject:|Issuer:|DNS:"

# Test HTTPS access
curl -I https://configmsp.com

# Expected response should include:
# HTTP/2 200
# server: nginx
# strict-transport-security: max-age=63072000; includeSubDomains; preload
```

---

### **Step 9: Set Up Auto-Renewal (Critical!)**

Certbot certificates expire every 90 days. Set up automatic renewal:

```bash
# Test renewal process (dry run)
sudo certbot renew --dry-run

# If successful, enable systemd timer (usually pre-configured)
sudo systemctl enable certbot.timer
sudo systemctl start certbot.timer

# Verify timer status
sudo systemctl status certbot.timer
```

**Create a renewal hook to reload Nginx after renewal:**
```bash
sudo nano /etc/letsencrypt/renewal-hooks/post/nginx-reload.sh
```

Paste:
```bash
#!/bin/bash
systemctl reload nginx
```

Make executable:
```bash
sudo chmod +x /etc/letsencrypt/renewal-hooks/post/nginx-reload.sh
```

---

## 🔍 Troubleshooting Common Issues

### **Issue: "No names were found in your configuration files"**
**Solution:** Certbot couldn't parse your config. Use webroot method (Step 6 above) instead of `--nginx` plugin.

### **Issue: "Failed authorization procedure"**
**Solution:** 
1. Verify DNS records point to your server IP:
   ```bash
   dig configmsp.com +short
   ```
2. Ensure port 80 is open in firewall:
   ```bash
   sudo ufw allow 80/tcp
   sudo ufw allow 443/tcp
   ```

### **Issue: "Connection refused" during challenge**
**Solution:** Temporarily disable firewall for testing:
```bash
sudo ufw disable
# Run certbot again
sudo ufw enable
```

### **Issue: Mixed content warnings after SSL install**
**Solution:** Update all resource URLs in `index.html` to use HTTPS or protocol-relative URLs:
```html
<!-- Change this: -->
<link rel="stylesheet" href="http://example.com/style.css">

<!-- To this: -->
<link rel="stylesheet" href="/style.css">
<!-- OR -->
<link rel="stylesheet" href="https://example.com/style.css">
```

---

## ✅ Final Verification Checklist

Run these commands to confirm everything works:

```bash
# 1. Check Nginx is running
sudo systemctl status nginx

# 2. Verify SSL certificate exists
sudo ls -la /etc/letsencrypt/live/configmsp.com/

# 3. Test HTTP → HTTPS redirect
curl -I http://configmsp.com
# Should show: HTTP/1.1 301 Moved Permanently → Location: https://...

# 4. Test HTTPS works
curl -I https://configmsp.com
# Should show: HTTP/2 200

# 5. Verify security headers
curl -I https://configmsp.com | grep -i "strict-transport-security\|x-frame-options\|content-security-policy"

# 6. Test SSL grade at SSL Labs
# Visit: https://www.ssllabs.com/ssltest/analyze.html?d=configmsp.com
# Target grade: A or A+
```

---

## 🚀 One-Command Recovery Script (If Stuck)

Save this as `fix-ssl.sh` and run with `sudo bash fix-ssl.sh`:

```bash
#!/bin/bash
set -e

DOMAIN="configmsp.com"
EMAIL="your-email@example.com"  # ← CHANGE THIS!

echo "🔧 Fixing SSL for $DOMAIN..."

# 1. Create ACME challenge directory
mkdir -p /var/www/letsencrypt/.well-known/acme-challenge
chown -R www-www-data /var/www/letsencrypt

# 2. Create minimal HTTP server block for Certbot
cat > /tmp/certbot-temp.conf <<EOF
server {
    listen 80;
    server_name $DOMAIN www.$DOMAIN;
    location /.well-known/acme-challenge/ {
        root /var/www/letsencrypt;
    }
    location / {
        return 301 https://\$host\$request_uri;
    }
}
EOF

# 3. Install temporary config
cp /tmp/certbot-temp.conf /etc/nginx/sites-available/certbot-temp
ln -sf /etc/nginx/sites-available/certbot-temp /etc/nginx/sites-enabled/certbot-temp
rm -f /etc/nginx/sites-enabled/default 2>/dev/null || true
nginx -t && systemctl reload nginx

# 4. Get certificate
certbot certonly --webroot -w /var/www/letsencrypt -d $DOMAIN -d www.$DOMAIN \
  --email $EMAIL --non-interactive --agree-tos --no-eff-email

# 5. Restore proper config (assuming you saved it earlier)
# If not, create it now using the full config from Step 1 above
echo "✅ Certificate obtained! Now restore your full Nginx config and reload."

echo "Next steps:"
echo "1. Create /etc/nginx/sites-available/$DOMAIN with full config"
echo "2. ln -sf /etc/nginx/sites-available/$DOMAIN /etc/nginx/sites-enabled/"
echo "3. nginx -t && systemctl reload nginx"
```

---

## 💡 Pro Tips

1. **Always test with `--dry-run` first:**
   ```bash
   sudo certbot renew --dry-run
   ```

2. **Monitor certificate expiration:**
   ```bash
   sudo certbot certificates
   ```

3. **Set up monitoring** (add to crontab):
   ```bash
   # Check SSL expiration weekly
   0 8 * * 1 /usr/bin/certbot certificates --quiet || echo "SSL cert expiring soon!" | mail -s "SSL Alert" your-email@example.com
   ```

4. **For production sites:** Add your domain to [HSTS Preload List](https://hstspreload.org/) after confirming HTTPS works perfectly for 1+ weeks.

---

Your website will now have **proper SSL/TLS encryption with A+ security ratings** and automatic renewals. The error occurred because Certbot needs a properly structured Nginx config with explicit `server_name` directives – which we've now implemented correctly. 🔐✨