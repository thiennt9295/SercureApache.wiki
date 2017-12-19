Welcome to the SercureApache wiki!
h1. Secure Apache with Let's Encrypt

h3. Add jessie backport and change sourses.list file

+ Add jessie backport
<pre>
sudo nano /etc/apt/sourses.list.d/backports.list
</pre>
add line:
<pre>
deb http://ftp.debian.org/debian jessie-backports main contrib non-free
</pre>
+ Open file sourses.list and replace *main* to *main contrib non-free*

h3. Update && upgrade 

<pre>
sudo apt-get update && sudo apt-get upgrade -y
</pre>

h3. Install the Let's Encrypt

<pre>
sudo apt-get install python-certbot-apache -t jessie-backports
</pre>

h3. Get ssl certificate

<pre>
sudo certbot certonly --webroot -w /var/www/html/erp -d erp.dfm-europe.com
-w: web root folder
-d: domain name
</pre>

h3. Redirect HTTP to HTTPS

+ Enable 2 two modules rewrite and ssl
<pre>
sudo a2enmod ssl rewrite
</pre>
+ Edit lines to virtual host file 
<pre>
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule (.*) https://%{SERVER_NAME}/$1 [R,L]
</pre>

h3. Defining a reverse proxy

+ Enable module proxy_http
<pre>
a2enmod proxy proxy_http
</pre>
+ Add lines to virtual host file
<pre>
ProxyPass / http://127.0.0.1:8069/
ProxyPassReverse / http://127.0.0.1:8069/
</pre>
- ProxyPass - This line tells the Apache to pass the request which is coming under root to the specified backend server address.
- ProxyPassReverse - Both ProxyPassReverse and ProxyOass should have the same configuration. The ProxyPassReverse makes the Apache server to change the header from the back end server response.

h3. Include ssl configure to virtual host file

<pre>
SSLEngine on
SSLCertificateFile /etc/letsencrypt/live/erp.dfm-europe.com/cert.pem
SSLCertificateKeyFile /etc/letsencrypt/live/erp.dfm-europe.com/privkey.pem
Include /etc/letsencrypt/options-ssl-apache.conf
</pre>

h3. Final virtual host file
<pre>
<VirtualHost *:80 *:443>
ServerName erp.dfm-europe.com
DocumentRoot /var/www/html/erp
<Directory /var/www/html/erp>
AllowOverride all
Require all granted
</Directory>
SSLEngine on
SSLCertificateFile /etc/letsencrypt/live/erp.dfm-europe.com/cert.pem
SSLCertificateKeyFile /etc/letsencrypt/live/erp.dfm-europe.com/privkey.pem
Include /etc/letsencrypt/options-ssl-apache.conf
ProxyPass / http://127.0.0.1:8069/
ProxyPassReverse / http://127.0.0.1:8069/
<Location />
Require all granted
</Location>
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule (.*) https://%{SERVER_NAME}/$1 [R,L]
</VirtualHost>
</pre>

h3. Restart apache

<pre>
sudo service apache2 restart
</pre>

h3. Verifying Certbot Auto-Renewal

<pre>
crontab -e
</pre>
add line:
<pre>
@weekly certbot renew
</pre>