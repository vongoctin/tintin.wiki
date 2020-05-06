# Hướng dẫn cấu hình master-slave cho postgresql version 12
Ví dụ chúng ta có 2 server cần cấu hình master-slave model: <br>
Master node: 10.133.36.95<br>
Slave node: 10.133.36.96<br>

Trước tiên bạn cần cài đặt postgresql 12 cho 2 servers như các hướng dẫn ở phần trước:<br>
[Hướng dẫn cài đặt postgres 12 từ Source Code (27/03/2020)](https://www.postgresql.vn/blog/caidat_pg12_from_sourcecode)<br>
[Hướng dẫn cấu hình postgresql service trong systemd(28/03/2020)](https://www.postgresql.vn/blog/caidat_postgresql_service_insystemd)<br>
