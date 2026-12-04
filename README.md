# SecureWifi

Repository tài liệu hướng dẫn thiết kế và triển khai hạ tầng WiFi an toàn cho môi trường trường học, sử dụng xác thực IEEE 802.1X kết hợp Active Directory và dịch vụ Windows NPS.

## Tổng quan

SecureWifi tập trung vào việc xây dựng mạng không dây có kiểm soát truy cập, phân đoạn mạng và cơ chế xác thực tập trung. Các tài liệu trong repository mô tả cách kết hợp RADIUS/NPS, pfSense, VLAN/802.1Q và Active Directory để bảo vệ thiết bị và tài nguyên mạng.

## Kiến trúc đề xuất

- **802.1X/EAP**: Xác thực người dùng hoặc thiết bị trước khi cấp quyền truy cập mạng.
- **Microsoft NPS**: Máy chủ RADIUS quản lý chính sách xác thực và cấp phát truy cập.
- **Active Directory**: Quản lý tài khoản người dùng, nhóm và chính sách truy cập tập trung.
- **pfSense**: Hỗ trợ cấu hình liên quan đến xác thực, truy cập và kiểm soát lưu lượng.
- **VLAN 802.1Q**: Phân đoạn mạng theo vai trò, giảm phạm vi lan truyền của các sự cố bảo mật.
- **Thiết bị AP/Switch**: Thực thi xác thực và forwarding các VLAN theo cấu hình dot1q.

## Danh sách tài liệu

| Tài liệu | Mô tả |
|---|---|
| [Thiết kế WiFi trường an toàn.docx](Thi%E1%BA%BFt%20k%E1%BA%BF%20WiFi%20tr%C6%B0%E1%BB%9Dng%20an%20to%C3%A0n.docx) | Thiết kế tổng thể hệ thống WiFi an toàn cho trường học |
| [CauHinhXacThucDOT1Q.docx](CauHinhXacThucDOT1Q.docx) | Hướng dẫn cấu hình xác thực và VLAN 802.1Q |
| [CauHinhXacThucPfsense.docx](CauHinhXacThucPfsense.docx) | Hướng dẫn cấu hình xác thực liên quan đến pfSense |
| [Giải thích cấu hình WiFi 802.1X NPS Active Directory.docx](Gi%E1%BA%A3i%20th%C3%ADch%20c%E1%BA%A5u%20h%C3%ACnh%20WiFi%20802.1X%20NPS%20Active%20Directory.docx) | Giải thích chi tiết các bước cấu hình WiFi 802.1X bằng NPS và Active Directory |

## Quy trình triển khai

1. Xây dựng và phân đoạn VLAN cho từng nhóm sử dụng mạng.
2. Cấu hình Active Directory, tài khoản và nhóm người dùng.
3. Cài đặt và cấu hình Microsoft Network Policy Server làm máy chủ RADIUS.
4. Cấu hình switch và access point hỗ trợ 802.1X, 802.1Q.
5. Kết nối thiết bị mạng trung gian với NPS và pfSense.
6. Tạo chứng chỉ máy chủ và cấu hình phương thức EAP phù hợp.
7. Tạo chính sách truy cập theo nhóm hoặc loại thiết bị.
8. Kiểm thử xác thực, phân VLAN và truy cập Internet.

## Mô hình truy cập đề xuất

- Chỉ cho phép thiết bị đã xác thực tham gia mạng.
- Phân tách mạng học sinh, giảng viên, quản trị và khách.
- Hạn chế truy cập ngang giữa các VLAN.
- Áp dụng chính sách RADIUS để kiểm soát thời gian và thiết bị truy cập.
- Ghi log sự kiện xác thực và giám sát bất thường.

## Yêu cầu tham khảo

- Microsoft Windows Server có Active Directory Domain Services
- Microsoft Network Policy Server
- Thiết bị switch/AP hỗ trợ IEEE 802.1X và VLAN 802.1Q
- pfSense hoặc thiết bị firewall tương đương
- Chứng chỉ phù hợp cho xác thực máy chủ hoặc chứng chỉ máy khách

## Cách sử dụng tài liệu

1. Đọc tài liệu **Thiết kế WiFi trường an toàn** để nắm kiến trúc tổng thể.
2. Tham khảo tài liệu giải thích 802.1X/NPS/Active Directory để hiểu từng thành phần.
3. Theo tài liệu cấu hình dot1q để thiết lập VLAN trên switch/AP.
4. Sử dụng tài liệu cấu hình pfSense cho các quy tắc truy cập và phân đoạn mạng.
5. Kiểm thử từng nhóm người dùng trước khi triển khai đầy đủ.

## Lưu ý bảo mật

- Không sử dụng EAP tùy chọn hoặc bỏ qua xác thực chứng chỉ trên thiết bị người dùng.
- Bảo vệ và giới hạn quyền truy cập quản trị RADIUS, Active Directory và pfSense.
- Sao lưu cấu hình định kỳ và kiểm tra nhật ký xác thực.
- Thay đổi thông tin đăng nhập mặc định và bảo mật mật khẩu thiết bị mạng.
- Thực hiện kiểm tra bảo mật định kỳ sau khi triển khai.

## Đóng góp

Các đề xuất cải tiến tài liệu, mô hình mạng hoặc cấu hình có thể được gửi qua GitHub Issues hoặc Pull Request.

## Giấy phép

Repository chưa cấu hình thông tin giấy phép. Vui lòng liên hệ chủ sở hữu trước khi sử dụng tài liệu ngoài phạm vi học tập hoặc tham khảo.
