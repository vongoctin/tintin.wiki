# 1. Pg_hint_plan là gì?

Pg_hint_plan là một công cụ dùng để quản lý , điều khiển các kế hoạch thực thi câu lệnh SQL bằng cách sử dụng định dạng '/*+' và '*/' này đặt trước câu lệnh SQL.
Nhờ đó mà ta có thể quyết định câu lệnh SQL được thực thi với kế hoạch tối ưu nhằm cải thiện tốc độ xử lý của SQL.

# 2. Qúa trình thực hiện một câu lệnh SQL:
  ![](https://www.postgresql.vn/blog/images/pghint_thucthisql.PNG)
# 3. Cài đặt pg_hint_plan:
Các version pg_hint_plan bạn có thể tải tại đây https://github.com/ossc-db/pg_hint_plan/releases

`tar xfz pg_hint_plan-REL12_1_3_7.tar.gz` <br>
![](https://www.postgresql.vn/blog/images/pg_hint01.PNG)
`cd pg_hint_plan-REL12_1_3_7`<br>
`make`<br>
`make install`<br>

![](https://www.postgresql.vn/blog/images/pg_hint02.PNG)
Cấu hình pg_hint_plan vào file config postgresql <br>
`$ vi $PGDATA/postgresql.conf` <br>
`shared_preload_libraries = 'pg_hint_plan'` <br>
Ngoài ra bạn có thêm các thuộc tính sau vào file config postgresql: <br>
`pg_hint_plan.enable_hint = on` : bật hay tắt pg_hint_plan  <br>
`pg_hint_plan.enable_hint_table = on` : bật hay tắt pg_hint_plan cho bảng <br>
`pg_hint_plan.debug_print = on` : bật hay tắt chế độ debug <br>
`pg_hint_plan.message_level = log`  bật hay tắt chế độ lưu log<br>
![](https://www.postgresql.vn/blog/images/pg_hint03.PNG)
`pg_ctl restart -D  $PGDATA`<br>
`test2=# create extension pg_hint_plan;`<br>
`CREATE EXTENSION`<br>

