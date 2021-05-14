Về hệ thống database thì vấn đề security chúng ta phải đặt lên hàng đầu. 
Sau đây tôi sẽ hướng dẫn cách cấu hình ssl seft-signed cho postgresql. 
## Step 1: Thực hiện tạo key cho server
Ví dụ ở đây tôi tạo key server 10 năm<br>
`sudo -iu postgres`<br>
`cd $PGDATA`<br>
`openssl req -new -x509 -days 3650 -nodes -text -out server.crt -keyout server.key -subj "/CN=pgserver02"`<br>
`cp server.crt root.crt`<br>
`chmod og-rwx server.key`<br>
![](https://github.com/vongoctin/pictures/blob/master/ssl01.PNG)

## Step 2: Thực hiện enable ssl cho postgresql
`vi $PGDATA/postgresql.conf`<br>
`ssl = on`<br>
`ssl_ca_file = 'root.crt'`<br>
`ssl_cert_file = 'server.crt'`<br>
`ssl_crl_file = ''`<br>
`ssl_key_file = 'server.key'`<br>
`ssl_ciphers = 'HIGH:MEDIUM:+3DES:!aNULL' # allowed SSL ciphers`<br>
`ssl_prefer_server_ciphers = on`<br>
`Restart PG`<br>
`pg_ctl restart -D $PGDATA`<br>
![](https://github.com/vongoctin/pictures/blob/master/ssl02.PNG)

## Step 3: Thực hiện tạo key và certificate cho user
Ví dụ tạo key 1 năm cho user<br>
`cd /home/postgres/test`<br>
Thực hiện tạo key<br>
`openssl req -new -nodes -keyout testuser.key -out testuser.csr -subj '/CN=testuser'`<br>
Tạo certificate 1 năm cho user<br>
`openssl x509 -days 365 -req -CAcreateserial -in testuser.csr -CA $PGDATA/root.crt -CAkey $PGDATA/server.key -out testuser.crt`<br>
Cấu hình quyền cho file private key<br>
`chmod og-rwx testuser.key`<br>
Kiểm tra certificate của user vừa tạo<br>
`openssl verify -CAfile $PGDATA/root.crt -purpose sslclient testuser.crt`<br>
![](https://github.com/vongoctin/pictures/blob/master/ssl03.PNG)

## Step 4: Thực hiện cho phép user và client kết nối đến server
`sudo su - postgres`<br>
`vi $PGDATA/pg_hba.conf`<br>
`hostssl <dbname> <username> <Client IP Adress>/32 cert`<br>
ví dụ:<br>
`hostssl dbname01 testuser 192.168.56.102/32 cert`<br>
`:wq`<br>

`pg_ctl -D $PGDATA reload`<br>
![](https://github.com/vongoctin/pictures/blob/master/ssl05.PNG)

## Step 5: Thực hiện testing kết nối từ client đến server với user key và chứng thực vừa tạo
`psql 'host=192.168.56.102 port=5432 dbname=dbname01 user=testuser sslmode=verify-full sslcert=testuser.crt sslkey=testuser.key sslrootcert=root.crt'`
![](https://github.com/vongoctin/pictures/blob/master/ssl06.PNG)

Vậy là chúng ta đã cấu hình xong ssl self-signed cho postgresql. 
Do khá bận nên tôi chỉ viết ngắn gọn cho trường hợp ssl mode verify-full. Bạn có thể tìm hiều và thử thêm cho các trường hợp khác.
Hy vọng sẽ giúp ích được cho bạn!!!
Cảm ơn

