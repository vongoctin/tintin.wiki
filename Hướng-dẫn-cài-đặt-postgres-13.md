# Hướng dẫn cài đặt postgres 13 beta 1
Vào ngày 21-05-2020, bản thử nghiệm Postgresql version 13 đã được công bố. Dự kiến cuối năm nay, chúng ta sẽ có bản chính thức của version 13.
Vậy còn chần chừ gì nữa, hãy thử nghiệm version 13 beta và cùng nhau tìm hiểu, đóng góp, chia sẻ những tính năng mới của version này nào
## Cài đặt các package hỗ trợ:
`# yum install -y gcc make systemd-devel zlib-devel readline-devel`
## Tạo postgres user 
`# useradd -m -s /bin/bash postgres`<br>
## Tiến hành Download source code PostgreSQL
`# cd /usr/local/src `<br>
`# wget https://ftp.postgresql.org/pub/source/v13beta1/postgresql-13beta1.tar.gz` <br>
![](https://www.postgresql.vn/blog/images/pg13_download.jpg)
(Hoặc bạn có thể download từ windows PC rồi dùng WinSCP copy lên server linux)
## Tiến hành giải nén:
`# gunzip postgresql-13beta1.tar.gz`<br>
`#  tar xf postgresql-13beta1.tar`<br>
`# cd postgresql-13beta1`<br>
`# chown postgres:postgres -R  postgresql-13beta1/ <br>
![](https://www.postgresql.vn/blog/images/pg13_setowner.jpg)

## Chuyển qua user postgres
`# sudo -iu postgres`

## Thực hiện build 
_### Thực hiện cấu hình:_<br>
`$ /usr/local/src/postgresql-13beta1 `<br>
`./configure --with-icu --with-openssl --with-systemd`<br>
_Chú ý: --with-systemd : hỗ trợ build với systemd_<br>

## Make a build
`$ make`<br>
<br>
![](https://www.postgresql.vn/blog/images/pg13_make.JPG)

## Kiểm tra trước khi cài đặt
`$ make check`<br>
<br>

## Tiến hành cài đặt
`$ sudo make install`<br>
<br>


## Cấu hình biến môi trường cho postgres server:
`$ DATA_DIR=/usr/local/pgsql/data`<br>
`$ sudo mkdir $DATA_DIR`<br>
`$ sudo chown postgres $DATA_DIR`<br>
`$ echo 'export PATH=$PATH:/usr/local/pgsql/bin' > /etc/profile.d/postgres.sh`<br>
## Khởi tạo database cluster
`$ initdb --encoding=UTF8 --locale=C -D $DATA_DIR`<br>
`$ pg_ctl -D /usr/local/pgsql/data start`<br>
<br>
![](https://www.postgresql.vn/blog/images/master/pg13_startdb.JPG)

<br>
**Như vậy bạn đã cài xong postgres 13 beta để trải nghiệm rồi**<br>
**Have a nice time**<br>
