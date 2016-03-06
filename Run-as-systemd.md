Any Spring Boot apps can executable as Linux's systemd.

**/etc/systemd/system/nomikai.service**:
```ini
[Unit]
Description=Nomikai Counter
After=syslog.target

[Service]
User=mikan
ExecStart=/usr/bin/java -jar /home/mikan/.../nomikai-counter-2.0.0-SNAPSHOT.jar --server.port=20000
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```

Commands:
```bash
systemctl daemon-reload
service nomikai start
```

When failed to start, please check `/var/log/syslog`.


Reference:

> 55 Installing Spring Boot applications
>
> http://docs.spring.io/spring-boot/docs/current/reference/html/deployment-install.html
