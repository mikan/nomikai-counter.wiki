Nomikai Counter supports mod_proxy configuration.

**/etc/apache2/sites-available/nomikai.conf**:
```apache
<virtualHost *:80>
        ServerName nomikai.tasktoys.com
        ProxyPreserveHost On
        ProxyPass / http://localhost:20000/
        ProxyPassReverse / http://localhost:20000/
        ProxyPassReverseCookieDomain apps.tasktoys.com nomikai.tasktoys.com
</VirtualHost>
```

Commands for enable:
```
a2ensite nomikai
service apache2 reload
```

*NOTE:* Require to configure DNS record (e.g. `cname nomikai apps`).