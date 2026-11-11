# comando-laboraotio-1-
aqui estaran dividida los comando que utilice 
Practica 1 
sudo mkdir /var/www/sitio1/var/www/sitio2
ls /var/www
sudo /var/www/sitio1/index.html.
<!DOCTYPE html>
<html>
</html></title>pagina 1</title></head>
<body>
      <hi>hOLA MUNO>
<body>
<html>
sudo nano /etc/httpd/conf.d/sitio1.com.conf
<VirtualHost *:80>
    ServerName sitio1.com
    ServerAlias www.sitio1.com
    DocumentRoot /var/www/sitio1.com

    <Directory /var/www/sitio1.com>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog /var/log/httpd/sitio1.com-error.log
    CustomLog /var/log/httpd/sitio1.com-access.log combined
</VirtualHost>
sudo systemctl enable httpd
sudo systemctl start httpd
sudo systemctl enable --now httpd
ServerAlias www.stiol.com
ServerAlias www.sitio1.com
<VirtualHost *:80>
    ServerName sitio1.com
    ServerAlias www.sitio1.com
    DocumentRoot /var/www/sitio1.com

    <Directory /var/www/sitio1.com>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog /var/log/httpd/sitio1.com-error.log
    CustomLog /var/log/httpd/sitio1.com-access.log combined
</VirtualHost>
sudo apachectl configtest

sudo mkdir -p /var/www/sitio1.com
echo "<h1>¡Servidor Apache funcionando en sitio1.com!</h1>" | sudo tee /var/www/sitio1.com/index.html
sudo chown -R apache:apache /var/www/sitio1.com
sudo chmod -R 755 /var/www/sitio1.com
sudo chcon -R -t httpd_sys_content_t /var/www/sitio1.com
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo systemctl reload httpd

Practica 2
sudo su 
sudo dnf install postfix mailx -y
sudo systemctl enable --now postfix
sudo firewall-cmd --permanent --add-service=smtp
sudo firewall-cmd --reload
sudo nano /etc/postfix/main.cf
systemcl enable --now postfix
postconf -e \
myhostname redhat-jean, localdonsin\

mydomain localdomain\

yoriginSmyhostnane\

(net interfaces toopback-only\

inet protocols tpve\

myneteorks 127.0.0.0/8\

relayhost [setp.gnatl.com):587\

satp sast auth enable yes\

satp sasl security opttons noanonysous\

satp tls security level encrypt"\
psotconf -n
umask 077
nano /etc/postfix/sasl_passwd 
[smtp.gmail.com]:587 oscarvalois23oyn@gmail.com 
chown root:root /etc/postfix/sasl_passwd /etc/postfix/sasl_passwd.db
chmod 600 /etc/postfix/sasl_passwd /etc/postfix/sasl_passwd.db
postmap /etc/postfix/sasl_passwd
systemctl restart postfix
postmap lmdb:/etc/postfix/sasl_passwd
chown rooot::root /etc/postflix/sasl_passwd
chmd 600 /etc/postflix/sasl_passwd
postfix check

systemctl restart postfix
systemcl startus postfix
printf 'Nombre:Oscar Valois\nMatricula:2025-2266 | mail -r oscarvalois23oyn@gmail.com -s 'MasbruFueALAGuerra' os3conadrian@gmail.com


