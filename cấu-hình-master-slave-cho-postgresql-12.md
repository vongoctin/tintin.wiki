# Hướng dẫn cấu hình master-slave cho postgresql version 12
Ví dụ chúng ta có 2 server cần cấu hình mô hình master-slave: <br>
Master node: 10.133.36.95<br>
Slave node: 10.133.36.96<br>

Trước tiên bạn cần cài đặt postgresql 12 cho 2 servers như các hướng dẫn ở phần trước:<br>
[Hướng dẫn cài đặt postgres 12 từ Source Code (27/03/2020)](https://www.postgresql.vn/blog/caidat_pg12_from_sourcecode)<br>
[Hướng dẫn cấu hình postgresql service trong systemd(28/03/2020)](https://www.postgresql.vn/blog/caidat_postgresql_service_insystemd)<br>

Bây giờ chúng ta tiến hành cấu hình mô hình master-slave:
## Thực hiện cấu hình cho master node
### step 01: Tạo thư mục archive wal
`$ sudo mkdir -p /usr/local/pgsql/archive/` <br>
`$ sudo chmod 700 /usr/local/pgsql/archive/`<br>
`$ sudo chown -R postgres:postgres /usr/local/pgsql/archive/`<br>

### step 02: Thực hiện cấu hình trên postgresql.conf
`$ cd /usr/local/pgsql/data`<br>
`$ vim postgresql.conf`<br>
<br>

`listen_addresses = '10.133.36.95'`<br>
`wal_level = hot_standby	`<br>
`synchronous_commit = on`<br>
`archive_mode = on`<br>
`archive_command = 'cp %p /usr/local/pgsql/archive/%f'`<br>
`max_wal_senders = 2`<br>
`wal_keep_segments = 10`<br>
`synchronous_standby_names = 'slave_db'`<br>
### step 03: Tạo new user với quyền replication
`sudo -u postgres psql`<br>
`postgres=# createuser --replication -P replica`<br>
`	Enter password for new role:`<br>
`	Enter it again:`<br>

### step 04: Thực hiện cấu hình trên pg_hba.conf
`$ cd /usr/local/pgsql/data/`<br>
`$ vim pg_hba.conf`<br>
<br>
` # Localhost`<br>
` host    replication    replica             127.0.0.1/32    md5`<br>
  
` # Master`<br>
` host    replication    replica             10.133.36.95/32   md5`<br>

` # Slave`<br>
` host    replication    replica             10.133.36.96/32   md5`<br>
### step 05: Khởi động lại postgresql database
`$ sudo systemctl restart postgresql`<br>
![](https://www.postgresql.vn/blog/images/master_slave01.jpg)
<br>
<br>
## Thực hiện cấu hình cho slave node
### step 01: Dừng chạy postgresql
`$ sudo systemctl stop postgresql`<br>
### step 02: Xóa tất cả file trong thư mục data 
`rm -rf /usr/local/pgsql/data/*`<br>
### step 03: Copy tất cả file từ thư mục data của master node sang slave node
`$ pg_basebackup -h 10.133.36.95 -U replica -p 5432 -D /usr/local/pgsql/data -Fp -Xs -P -R`<br>
![](https://www.postgresql.vn/blog/images/master_slave03.jpg)
### step 04: Tạo file standby.signal 
(Chú ý: đây là điểm khác biệt của version 12 so với các version trước)<br>
`touch /usr/local/pgsql/data/standby.signal`<br>
### step 05: Thực hiện khai báo cấu hình vào file config postgres
`$ cd /usr/local/pgsql/data`<br>
`$ vim postgresql.conf`<br>
`listen_addresses = '10.133.36.96'`<br>
`hot_standby = on`<br>
<br>
`$ cd /usr/local/pgsql/data`<br>
`$ vim postgresql.auto.conf`<br>
`	primary_conninfo = 'user=replica password=root host=10.133.36.95 port=5432 sslmode=prefer sslcompression=0 gssencmode=disable target_session_attrs=any application_name=slave_db'`<br>

### step 06: khởi động postgresql service
`sudo systemctl start postgresql`<br>
 <br>
## Kiểm tra lại kết quả
`$ psql -x -c "select * from pg_stat_replication"` <br>
![](https://www.postgresql.vn/blog/images/master_slavecheck.jpg)
<br>
**Như vậy bạn đã cấu hình xong mô hình master-slave cho postgresql version 12. Và bạn thấy điểm khác biệt là vesion 12 sẽ không còn file recovery.conf như các version trước nữa.Hãy khám phá thêm những điểm khác biệt của version 12 ở các bài viết tiếp nhé**