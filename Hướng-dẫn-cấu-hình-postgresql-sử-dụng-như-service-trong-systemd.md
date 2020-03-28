# Tạo file postgresql service trong sysytemd
$ sudo nano /etc/systemd/system/postgresql.service

## Cập nhật nội dung dưới vào file  postgresql.service file và lưu nó
_(Chú ý kiểm tra /usr/local/pgsql/bin/postgres -D /usr/local/pgsql/data có đúng đường dẫn mà bạn đã cài đặt chưa nhé)_
`[Unit]` <br>
`Description=PostgreSQL database server`<br>
`Documentation=man:postgres(1)`<br>
`After=network-online.target`<br>

`[Service]`<br>
`Type=notify`<br>
`User=postgres`<br>
`ExecStart=/usr/local/pgsql/bin/postgres -D /usr/local/pgsql/data`<br>
`ExecReload=/bin/kill -HUP $MAINPID`<br>
`KillMode=mixed`<br>
`KillSignal=SIGINT`<br>
`TimeoutSec=0`<br>

`[Install]`<br>
`WantedBy=multi-user.target`

# Tiến hành enable service postgresql cho servers
`$ sudo systemctl daemon-reload`<br>
`$ sudo systemctl enable postgresql`<br>

# Start postgresql và kiểm tra 
`$ sudo systemctl start postgresql`<br>
`$ sudo systemctl status postgresql`<br>
![](https://www.postgresql.vn/blog/images/setting_systendservice_for_postgresql.png)
