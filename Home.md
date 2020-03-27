# Hướng dẫn cài đặt postgres 12 từ Source Code
## Cài đặt các package hỗ trợ:
`# yum install -y gcc make systemd-devel zlib-devel readline-devel`
## Tạo postgres user 
`# useradd -m -s /bin/bash postgres`<br>
`# usermod -aG wheel postgres`<br>
`# passwd postgres`<br>
## Chuyển qua user postgres
`# su postgres`
## Tiến hành Download source code PostgreSQL
wget https://ftp.postgresql.org/pub/source/v12.0/postgresql-12.0.tar.gz <br>
(Hoặc bạn có thể download từ windows PC rồi dùng WinSCP copy lên server linux)
## Tiến hành giải nén:
`$ gunzip postgresql-12.1.tar.gz`<br>
`$ tar xf postgresql-12.1.tar`<br>
`$ cd postgresql-12.1`<br>
![](https://github.com/vongoctin/pictures/blob/master/01.png)
## Thực hiện build 
_### Thực hiện cấu hình:_<br>
`./configure --with-icu --with-openssl --with-systemd`<br>
_Chú ý: --with-systemd : hỗ trợ build với systemd_<br>
![](https://github.com/vongoctin/pictures/blob/master/02.png)
## Make a build
`$ make`<br>
<br>
![](https://github.com/vongoctin/pictures/blob/master/03.png)
## Kiểm tra trước khi cài đặt
`$ make check`<br>
<br>
![](https://github.com/vongoctin/pictures/blob/master/04.png)
## Tiến hành cài đặt
`$ sudo make install`<br>
<br>
![](https://github.com/vongoctin/pictures/blob/master/05.png)
<br>
## Cấu hình biến môi trường cho postgres server:
`$ DATA_DIR=/usr/local/pgsql/data`<br>
`$ sudo mkdir $DATA_DIR`<br>
`$ sudo chown postgres $DATA_DIR`<br>
`$ echo 'export PATH=$PATH:/usr/local/pgsql/bin' > /etc/profile.d/postgres.sh`<br>
## Khởi tạo database cluster
`$ initdb --encoding=UTF8 --locale=C -D $DATA_DIR`<br>
<br>
![](https://github.com/vongoctin/pictures/blob/master/06.png)
<br>
**Như vậy bạn đã cài xong postgres 12 cho server centos linux**<br>
**Bài viết sau chúng tôi sẽ hướng dẫn bạn cấu hình master-slave server cho postgres 12 nhé**<br>
