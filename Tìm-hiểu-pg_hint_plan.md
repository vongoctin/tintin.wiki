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
`pg_hint_plan.enable_hint_table = on` : bật hay tắt pg_hint_pl``an cho bảng <br>
`pg_hint_plan.debug_print = on` : bật hay tắt chế độ debug <br>
`pg_hint_plan.message_level = log`  bật hay tắt chế độ lưu log<br>
![](https://www.postgresql.vn/blog/images/pg_hint03.PNG)
`pg_ctl restart -D  $PGDATA`<br>
`test2=# create extension pg_hint_plan;`<br>
`CREATE EXTENSION`<br>
# 4. Testing và sử dụng pg_hint_plan
`create table t1 (c1 int, c2 int, c3 int, dummy char(100));`<br>
`create index t1_idx1 on t1 (c1, c2, c3);`<br>
`create index t1_idx2 on t1 (c2, c3);`<br>
`create index t1_idx3 on t1 (c3);`<br>
`create index t1_idx4 on t1 (c1); `<br>
  <br>
`create table t2 (c1 int, c2 int, c3 int, dummy char(100));`<br>
`create index t2_idx1 on t2 (c1, c2, c3);`<br>
`create index t2_idx2 on t2 (c2, c3);`<br>
`create index t2_idx3 on t2 (c3);`<br>
  
`create table t3 (c1 int, c2 int, c3 int, dummy char(100));`<br>
`create index t3_idx1 on t3 (c1, c2, c3);`<br>
`create index t3_idx2 on t3 (c2, c3);`<br>
`create index t3_idx3 on t3 (c3); `<br>
![](https://www.postgresql.vn/blog/images/pg_hint04.PNG)
`insert into t1 select 1, mod(c1,100), mod(c1,1000), 'dummy' from generate_series(1,100000) c1;`<br>
`insert into t2 select 1, mod(c1,100), mod(c1,1000), 'dummy' from generate_series(1,10000) c1;`<br>
`insert into t3 select 1, mod(c1,100), mod(c1,1000), 'dummy' from generate_series(1,100) c1;`<br>

` /*+ IndexScan(t1 t1_idx1) */`
` explain analyze`
 `select *`
 `from   t1`
 `where  c1=1`
 `and    c2=10`
 `and    c3=100`

![](https://www.postgresql.vn/blog/images/pg_hint05.PNG)
`/*+ IndexScan(t1 t1_idx4) */`
` explain analyze`
 `select *`
 `from   t1`
 `where  c1=1`
 `and    c2=10`
 `and    c3=100`

![](https://www.postgresql.vn/blog/images/pg_hint06.PNG)
` /*+ Leading(c b a) NestLoop(c b) HashJoin(c b a) */`
` explain analyze`
 `select a.*, b.*, c.*`
 `from   t1 a, t2 b, t3 c`
 `where  a.c1=b.c1`
 `and    a.c2=b.c2`
 `and    a.c3=b.c3`
 `and    b.c1=c.c1`
 `and    b.c2=c.c2`
 `and    b.c3=c.c3`

![](https://www.postgresql.vn/blog/images/pg_hint07.PNG)
`/*+ Leading(a b c) HashJoin(a b) NestLoop(a b c) */`
`explain analyze`
`select a.*, b.*, c.*`
`from   t1 a, t2 b, t3 c`
`where  a.c1=b.c1`
`and    a.c2=b.c2`
`and    a.c3=b.c3`
`and    b.c1=c.c1`
`and    b.c2=c.c2`
`and    b.c3=c.c3`

![](https://www.postgresql.vn/blog/images/pg_hint08.PNG)
`INSERT INTO hint_plan.hints(norm_query_string, application_name, hints)`
    `VALUES (`
        `'explain analyze select * from t1 t where c1=?;',`
        `'',`
        `'SeqScan(t)'`
    `);`
<br>
`select * from hint_plan.hints;`<br>
`explain analyze select * from t1 t where c1=10;`<br>
![](https://www.postgresql.vn/blog/images/pg_hint09.PNG)

Hoặc có thể đặt pg_hint_plan vào trong câu lệnh SQL<br>
![](https://www.postgresql.vn/blog/images/pg_hint10.JPG)
# 5. Tìm hiểu thêm về các phương pháp truy xuất dự liệu
<table class="blueTable"><thead><tr><th>Phương pháp scan</th>
<th>Giải thích </th>
</tr></thead><tbody><tr><td>SeqScan(table)</td>
<td>Truy xuất theo thứ tự trên bảng</td>
</tr><tr><td>TidScan(table)</td>
<td>Truy xuất TID(Tuple ID0 trên bảng</td>
</tr><tr><td>IndexScan(table[ index...])</td>
<td>Truy xuất dựa theo index</td>
</tr><tr><td>IndexOnlyScan(table[ index...])</td>
<td>Chỉ truy xuất dựa theo index mà không truy cập table</td>
</tr><tr><td>BitmapScan(table[ index...])</td>
<td>Chỉ truy xuất dựa theo Bitmap</td>
</tr><tr><td>IndexScanRegexp(table[ POSIX Regexp...])</td>
<td>Truy xuất chỉ mục dựa theo các mẫu Regrex</td>
</tr><tr><td>IndexOnlyScanRegexp(table[ POSIX Regexp...])</td>
<td>Truy xuất chỉ mục dựa theo các mẫu Regrex mà không truy cập bảng</td>
</tr><tr><td>BitmapScanRegexp(table[ POSIX Regexp...])</td>
<td>Truy xuất Bitmap dựa theo các mẫu Regrex chỉ định</td>
</tr><tr><td>NoSeqScan(table)</td>
<td>Truy xuất không theo thứ tự</td>
</tr><tr><td>NoTidScan(table)</td>
<td>Truy xuất không theo TID</td>
</tr><tr><td>NoIndexScan(table)</td>
<td>Truy xuất không theo chỉ mục</td>
</tr><tr><td>NoIndexOnlyScan(table)</td>
<td>Truy xuất không theo chỉ mục mà không cần truy cập</td>
</tr><tr><td>NoBitmapScan(table)</td>
<td>Truy xuất không theo Bitmap</td>
</tr></tbody></table><br>

<table class="blueTable"><thead><tr><th>Phương pháp join</th>
<th>Giải thích </th>
</tr></thead><tbody><tr><td>NestLoop(table table[ table...])</td>
<td>Vòng lặp lồng nhau bắt buộc cho các liên kết bao gồm các bảng được chỉ định.</td>
</tr><tr><td>HashJoin(table table[ table...])</td>
<td>Tạo kết nối dựa theo bảng băm của các bảng được chỉ định.</td>
</tr><tr><td>MergeJoin(table table[ table...])</td>
<td>Hợp nhất các liên kết của các bảng chỉ định</td>
</tr><tr><td>NoNestLoop(table table[ table...])</td>
<td>Ngược lại với Nestloop</td>
</tr><tr><td>NoHashJoin(table table[ table...])</td>
<td>Ngược lại với Hashjoin</td>
</tr><tr><td>NoMergeJoin(table table[ table...])</td>
<td>Ngược lại với MergeJoin</td>

</tr></tbody></table><br>