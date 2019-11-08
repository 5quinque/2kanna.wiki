```
<VirtualHost *:80>
  ServerName domain.tld

  Header set Content-Security-Policy "default-src 'self';
  Header always set X-Frame-Options "SAMEORIGIN"
  Header set Referrer-Policy same-origin
  Header always set X-Content-Type-Options "nosniff"

  ## Vhost docroot
  DocumentRoot "/var/www/domain.tld/public"

  ## Directories, there should at least be a declaration for /var/www/domain.tld/public_html

  <FilesMatch "\.php$">
    Require all granted
    SetHandler proxy:unix:/run/php-fpm/domain.sock|fcgi://localhost/
  </FilesMatch>

  ## Logging
  ErrorLog "/var/www/domain.tld/httpdlogs/error_log"
  ServerSignature Off
  CustomLog "/var/www/domain.tld/httpdlogs/access_log" combined

  ## Server aliases
  ServerAlias www.domain.tld

  RewriteEngine on
  RewriteCond %{SERVER_NAME} =www.domain.tld[OR]  
  RewriteCond %{SERVER_NAME} =domain.tld
  RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>

<Directory "/var/www/domain.tld/public">
AllowOverride All
</Directory>
```