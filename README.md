## 1. Giới thiệu dự án
Dự án mô phỏng thiết kế và triển khai hệ thống mạng doanh nghiệp bằng phần mềm Cisco Packet Tracer.

Mục tiêu của dự án là xây dựng hệ thống mạng có khả năng kết nối giữa nhiều phòng ban, hỗ trợ định tuyến nội bộ, kết nối WAN và cung cấp các dịch vụ mạng cơ bản.

## 2. Công nghệ và giao thức sử dụng
- VLAN: Phân chia mạng theo từng phòng ban.
- Trunking (IEEE 802.1Q): Kết nối và truyền dữ liệu giữa các VLAN.
- Inter-VLAN Routing: Định tuyến giữa các VLAN.
- EtherChannel: Gộp liên kết sử dụng LACP và PAgP.
- OSPF Multi-Area: Định tuyến động giữa các khu vực mạng.
- IPv4 và IPv6: Cấu hình địa chỉ và kết nối mạng.
- WAN: Kết nối giữa các mạng thông qua Router.
- GRE Tunnel: Thiết lập đường hầm kết nối giữa các mạng.
- Network Services: Cấu hình các dịch vụ DNS, Email và TFTP.

## 3. Mô hình hệ thống mạng
Hệ thống bao gồm:
- Nhiều Router kết nối với nhau thông qua mạng WAN.
- Switch Layer 2 và Layer 3.
- Các VLAN đại diện cho những phòng ban và khu vực mạng khác nhau.
- Máy chủ cung cấp các dịch vụ mạng.
- Hệ thống kết nối giữa mạng nội bộ và Internet mô phỏng.

## 4. Nội dung triển khai
- Thiết kế sơ đồ mạng tổng thể trên Cisco Packet Tracer.
- Cấu hình VLAN và phân chia địa chỉ IP cho từng mạng.
- Cấu hình Trunking và Inter-VLAN Routing.
- Triển khai EtherChannel với hai giao thức LACP và PAgP.
- Cấu hình định tuyến động OSPF Multi-Area.
- Triển khai định tuyến và kết nối IPv4/IPv6.
- Cấu hình kết nối WAN giữa các Router.
- Thiết lập GRE Tunnel.
- Cấu hình và kiểm tra các dịch vụ DNS, Email và TFTP.

## 5. Kiểm tra và xử lý sự cố
Sử dụng các lệnh Cisco IOS để kiểm tra hoạt động của hệ thống:
- ping: Kiểm tra khả năng kết nối.
- traceroute: Kiểm tra đường đi của gói tin.
- show ip route: Kiểm tra bảng định tuyến.
- show ip ospf neighbor: Kiểm tra trạng thái láng giềng OSPF.
- show etherchannel summary: Kiểm tra trạng thái EtherChannel.

## 6. Công cụ thực hiện
- Cisco Packet Tracer.

## 7. Tài liệu dự án
### 7.1. File lệnh cấu hình
- [Cấu hình](Configuration)
### 7.1.File mô phỏng hệ thống mạng (.pkt).
- [Tải xuống Cisco Packet Tracer Lab](packet-tracer.pkt)
### 7.3.Hình ảnh sơ đồ topology.
- ![Sơ đồ mạng doanh nghiệp](topology.png)
### 7.4.Hình ảnh kết quả kiểm tra kết nối và hoạt động của hệ thống.
- ![Ping VLAN](pingvlan.png)
- ![OSPF Neighbor](ospfnei.png)
- ![EtherChannel](etherchannel.png)
- ![EtherChannel](etherchannel2.png)
- ![EtherChannel](etherchannel3.png)
- ![Gre-Tunnel](tunnel.png)
- ![Gre-Tunnel](tunnel2.png)
- ![Routing Table](table.png)
