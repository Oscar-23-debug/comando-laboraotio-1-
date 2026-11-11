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
