# Thiết kế chính sách bảo mật cho hệ thống LMS

## Tính năng bắt buộc

1. Chính sách mật khẩu
    - Độ dài tối thiểu: 8-15 ký tự.
    - Yêu cầu bắt buộc phải có 1 ký tự thuộc nhóm: Chữ hoa, chữ thường, số, ký tự đặc biệt.
    - Có yêu cầu ký tự đặc biệt ít nhất 1 ký tự.
    - Không cho phép sử dụng mật khẩu cũ bằng cách mỗi lần đổi mật khẩu lưu vào bảng history_changes_password để đối chiếu
    - Khi người nhập mật khẩu sai 5 lần: Khóa 60 giây mới cho nhập tiếp.

2. Chính sách access token
    - Thời gian tồn tại của Access Token: 15 phút.
    - Những thông tin được lưu trong payload là: sub, username, role, exp, iat, iss.
    - Những thông tin tuyệt đối không được lưu: password, hash_password, email, phone_number, address.
    - Cách xử lý khi token hết hạn: Khi access token hết hạn thì client sẽ gửi refesh token server sẽ kiểm tra nếu refesh token còn hạn thì sẽ cấp một access token khác cho người dùng.
    - Cách xử lý khi tài khoản bị khóa nhưng token vẫn còn hạn: Sẽ có cơ chế tự động thu hồi quyền với những tài khoản đã bị khóa hoặc ngưng hoạt động.

3. Chính sách đăng nhập
    - Số lần đăng nhập sai cho phép: 5 Lần.
    - Thời gian khóa tài khoản: 1 phút.
    - Có lưu lịch sử đăng nhập.
    - Có thông báo khi đăng nhập từ thiết bị lạ.

4. Chính sách phân quyền:
| Chức năng | Student | Teacher | Training manager | Admin |
| - | - | - | - | - |
| Xem thông tin cá nhân | Có | Có | Có | Có |
| Xem điểm cá nhân | Có | Không | Không | Không |
| Nhập điểm | Không | Có | Có | Có |
| Quản lý tài khoản | Không | Không | Hạn chế | Có |
| Đổi thông tin tài khoản | Có | Có | Có | Có |
| Đăng bài giảng và bài kiểm tra | Không | Có | Có | Có |
| Kiểm duyệt bài giảng | Không | Không | Không | Có |

5. Sơ đồ luồng xác thực
Vẽ luồng:

Người dùng nhập tài khoản

        ↓

Kiểm tra email -> Không có -> Từ chối và báo lỗi

        ↓ Có

Kiểm tra mật khẩu bằng Bcrypt -> Không đúng -> Từ chối và báo lỗi

        ↓ Đúng

Kiểm tra trạng thái tài khoản -> Không hoạt động (Khóa) -> Từ chối và báo lỗi

        ↓ Hoạt động

Sinh Access Token

        ↓

Client lưu và gửi token

        ↓

Server kiểm tra token -> Không được phép -> Từ chối

        ↓ được phép

Cho phép truy cập

## Tính năng sáng tạo

1. Refesh token
    - Thời gian tồn tại của refesh token: 30 ngày.
    - Cách xử lý khi token hết hạn: Hệ thống tự động logout và yêu cầu đăng nhập lại.
    - Cách xử lý khi tài khoản bị khóa nhưng token còn hạn: Sẽ có cơ chế tự động thu hồi quyền với những tài khoản đã bị khóa hoặc ngưng hoạt động.

2. Theo dõi thiết bị đăng nhập.
    - Có ghi lại thiết bị đăng nhập.
    - Có ghi lại thời gian và IP Address thiết bị đang đăng nhập -> Tìm vị trí gần đúng của thiết bị đăng nhập.

3. Thu hồi token
    - Trong tài khoản bị khóa hoặc ngưng hoạt động: Sẽ thu hồi lại token còn hạn cho đến khi thỏa mãn yêu cầu thì cấp lại.
    - Trường hợp tài khoản bị đình chỉ hoạt động: Sẽ thu hồi token còn hạn trong thời gian đình chỉ sau khi hết đình chỉ cần xác minh lại và cấp token mới.

4. CAPTCHA sau nhiều lần đăng nhập sai
    - Sau khoảng 2 lần đăng nhập sai sẽ hiện mã CAPTCHA.

5. Xác thực hai lớp (Khuyến khích người dùng sử dụng tính năng này)
    - Lớp thứ nhất yêu cầu nhập mật khẩu.
    - Lớp thứ hai yêu cầu sử dụng một trong các phương thức như: Gửi mã OTP về số điện thoại, email, hoặc thông qua mã Google Authenticator để xác thực bước thứ 2 tránh lộ mật khẩu và mất tài khoản.

6. Nhật ký bảo mật
    - Thông báo về các hoạt động đổi mật khẩu, email, số điện thoại.
    - Thông báo về các lượt khóa tài khoản do nhập mật khẩu sai.

7. Cảnh baoas đăng nhập bất thường
    - Có yêu cầu xác thực gửi về tài khoản khi phát hiện có thiết bị lạ đăng nhập.
    - Đề xóa logout các thiết bị đăng nhập bất thường.
