# 1. Định nghĩa
pg_show_plans is a free PostgreSQL tool which allows you to monitor execution plans in real-time. <br>
pg_show_plans là một công cụ PostgreSQL miễn phí cho phép bạn giám sát các SQL Execution plan trong thời gian thực.  <br>
Từ trước đến nay, chúng ta không có cách nào theo dõi các SQL Execution plan trong khi câu lệnh SQL vẫn đang chạy. <br>
 Bây giờ bạn có thể thấy chính xác những gì đang diễn ra trên máy chủ của mình - trực tiếp và trong thời gian thực với pg_show_plans. <br>

# 2. Cách cài đặt pg_show_plans tool
## Bước 1: download gói pg_show_plans 
`$ sudo git clone https://github.com/cybertec-postgresql/pg_show_plans.git`<br>
![](https://www.postgresql.vn/blog/images/psp_step01.jpg) <br>
## Bước 2: Cài đặt pg_show_plans
`$ cd pg_show_plans`<br>					
`$ sudo make` <br>					
![](https://www.postgresql.vn/blog/images/psp_step02.jpg)<br>
`$ sudo make install`	
![](https://www.postgresql.vn/blog/images/psp_step02_01.jpg)		
## Bước 3 : Thêm cấu hình tại postgresql.conf và khởi động lại DB 
`vi postgresql.conf `<br>	
`shared_preload_libraries = 'pg_show_plans'` <br>					
![](https://www.postgresql.vn/blog/images/psp_step03.jpg)<br>
`$ pg_ctl -D /ur/local/pgsql/data restart` <br>
![](https://www.postgresql.vn/blog/images/psp_step03_01.jpg)<br>	
## Bước 4: Tạo pg_show_plans extension trong postgresql
`$ psql -c "CREATE EXTENSION pg_show_plans;"`<br>
# 3. Cách sử dụng
`SELECT * FROM pg_show_plans; 	`<br>
`SELECT p.pid, p.level, p.plan, a.query FROM pg_show_plans p 	
    LEFT JOIN pg_stat_activity a	
    ON p.pid = a.pid AND p.level = 0 ORDER BY p.pid, p.level;	`<br>
![](https://www.postgresql.vn/blog/images/psp_step05.jpg) <br>	

## Cách enable and disable pg_show_plans 
pg_show_plans_disable() dùng để disable pg_show_plans trong postgresql<br>	
pg_show_plans_enable() dùng để enable pg_show_plans trong postgresql<br>	

## Cách thay đổi format hiển thị
pgsp_format_json() Hiển thị dạng json<br>	
pgsp_format_text() Hiển thị dạng text<br>	
![](https://www.postgresql.vn/blog/images/psp_step05_01.jpg)
