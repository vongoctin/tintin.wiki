# 1. Pg_hint_plan là gì?

Pg_hint_plan là một công cụ dùng để quản lý , điều khiển các kế hoạch thực thi câu lệnh SQL bằng cách sử dụng định dạng '/*+' và '*/' này đặt trước câu lệnh SQL.
Nhờ đó mà ta có thể quyết định câu lệnh SQL được thực thi với kế hoạch tối ưu nhằm cải thiện tốc độ xử lý của SQL.

# 2. Qúa trình thực hiện một câu lệnh SQL:
  ![](https://www.postgresql.vn/blog/images/pghint_thucthisql.PNG)
# 3. Cài đặt pg_hint_plan:
Các version pg_hint_plan bạn có thể tải tại đây https://github.com/ossc-db/pg_hint_plan/releases

tar xfz pg_hint_plan-REL12_1_3_7.tar.gz <br>
![](https://www.postgresql.vn/blog/images/pg_hint01.PNG)<br>
cd pg_hint_plan-REL12_1_3_7<br>
make<br>
make install<br>

![](https://www.postgresql.vn/blog/images/pg_hint02.PNG)