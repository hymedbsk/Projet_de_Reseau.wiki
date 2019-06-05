## [default.conf](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/WEB/default.conf)
***Ce fichier est le fichier où est défini le premier VirtualHost.***
```
<VirtualHost *:80>
	ServerAdmin he201575@students.ephec.be
	DocumentRoot /var/www/html
	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

## [wt12.ephec-ti.be.conf](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/WEB/wt12.ephec-ti.be.conf)
***Ce fichier contient la configuration du VirtualHost pour le site www.wt12.ephec-ti.be***
```
<VirtualHost *:80>
	ServerAdmin he201575@students.ephec-ti.be
	ServerName www.wt12.ephec-ti.be
	
	DocumentRoot /var/www/wt12.ephec-ti.be
	Redirect permanent / https://www.wt12.ephec-ti.be
</VirtualHost>

<VirtualHost *:443>
	ServerAdmin he201575@students.ephec-ti.be
	ServerName www.wt12.ephec-ti.be
	DocumentRoot /var/www/wt12.ephec-ti.be
	
	<Directory "/var/www/wt12.ephec-ti.be">
		Options -Indexes +FollowSymLinks
		AllowOverride none
		Require all granted
		
	</Directory>
	
	

	ErrorLog ${APACHE_LOG_DIR}/wt12.ephec-ti.be.error.log
	CustomLog ${APACHE_LOG_DIR}/wt12.ephec-ti.be.access.log combined
	
</VirtualHost>
```


## [b2b.wt12.ephec-ti.be.conf](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/WEB/b2b.wt12.ephec-ti.be.conf)
***Ce fichier contient la configuration du VirtualHost pour le site b2b.wt12.ephec-ti.be.***
```
<VirtualHost *:80>
	ServerAdmin he201575@students.ephec.be
	ServerName b2b.wt12.ephec-ti.be
	
	DocumentRoot /var/www/b2b.wt12.ephec-ti.be
	Redirect permanent / https://b2b.wt12.ephec-ti.be
	
</VirtualHost>
<VirtualHost *:443>
	ServerAdmin he201575@students.ephec.be
	ServerName b2b.wt12.ephec-ti.be
	DocumentRoot /var/www/b2b.wt12.ephec-ti.be
	<Directory "/var/www/b2b.wt12.ephec-ti.be">
		Options +FollowSymLinks
		AllowOverride all
		Require all granted
	</Directory>
	
</VirtualHost>
```


## [intranet.wt12.ephec-ti.be](https://github.com/hymedbsk/Projet_de_Reseau/blob/master/WEB/intranet.wt12.ephec-ti.be.conf)
***Ce fichier contient la configuration du VirtualHost pour le site intranet.wt12.ephec-ti.be.***
```
<VirtualHost *:80>
	ServerAdmin he201575@students.ephec.be
	ServerName intranet.wt12.ephec-ti.be
	
	DocumentRoot /var/www/intranet.wt12.ephec-ti.be
	
	
</VirtualHost>
<VirtualHost *:443>
	ServerAdmin he201575@students.ephec.be
	ServerName intranet.wt12.ephec-ti.be
	DocumentRoot /var/www/intranet.wt12.ephec-ti.be
	<Directory "/var/www/intranet.wt12.ephec-ti.be">
		Options +FollowSymLinks
		AllowOverride all
		Require all granted
	</Directory>
	
</VirtualHost>
```


