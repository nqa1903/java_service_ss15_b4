1. Vai trò của UserDetailsService

UserDetailsService là thành phần chịu trách nhiệm tải thông tin người dùng từ nguồn dữ liệu (Database, LDAP, API,...).

Interface:

public interface UserDetailsService {
UserDetails loadUserByUsername(String username)
throws UsernameNotFoundException;
}

Ví dụ:

@Service
public class CustomUserDetailsService
implements UserDetailsService {

    @Autowired
    private UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String username) {

        User user = userRepository
                .findByUsername(username)
                .orElseThrow(
                    () -> new UsernameNotFoundException(
                        "User not found"));

        return org.springframework.security.core.userdetails.User
                .builder()
                .username(user.getUsername())
                .password(user.getPassword())
                .authorities(
                    user.getRoles()
                        .stream()
                        .map(Role::getName)
                        .toArray(String[]::new)
                )
                .build();
    }
}
Chức năng chính

Khi người dùng đăng nhập:

username = librarian01
password = 123456

Spring Security sẽ:

Gọi loadUserByUsername("librarian01")
Truy vấn database
Lấy:
username
password hash
roles
Trả về đối tượng UserDetails

Ví dụ:

Username: librarian01

Password:
$2a$10$0L9y...

Roles:
ROLE_USER
ROLE_LIBRARIAN
2. Vai trò của PasswordEncoder

PasswordEncoder chịu trách nhiệm:

Mã hóa mật khẩu khi đăng ký
String encodedPassword =
passwordEncoder.encode("123456");

Kết quả:

$2a$10$hSmG8NVGfA...

Lưu xuống database:

username: librarian01

password:
$2a$10$hSmG8NVGfA...
So sánh mật khẩu khi đăng nhập

Người dùng nhập:

123456

Spring Security thực hiện:

passwordEncoder.matches(
"123456",
"$2a$10$hSmG8NVGfA..."
);

Kết quả:

true

=> Đăng nhập thành công.

3. Tại sao Plain Text Password cực kỳ nguy hiểm?

Ví dụ database:

users

username    password
-------------------------
admin       admin123
user01      123456
user02      password

Nếu database bị lộ:

Attacker đọc được ngay toàn bộ mật khẩu.

Hậu quả:

Chiếm quyền tài khoản
Truy cập dữ liệu người dùng
Tấn công sang các hệ thống khác
Credential Stuffing Attack

Ví dụ:

Facebook: 123456
Gmail: 123456
Banking: 123456

Một lần lộ dữ liệu có thể ảnh hưởng nhiều hệ thống khác.

4. Tại sao NoOpPasswordEncoder nguy hiểm?

Ví dụ:

@Bean
public PasswordEncoder passwordEncoder() {
return NoOpPasswordEncoder.getInstance();
}

Thực chất:

encode("123456")

Kết quả:

123456

Không hề mã hóa.

Kiểm tra:

matches("123456", "123456")

Chỉ là so sánh chuỗi.

Rủi ro

Nếu hacker truy cập được:

Database Backup
Log File
SQL Dump
Developer Machine

Thì toàn bộ mật khẩu bị lộ ngay lập tức.

5. Tại sao BCryptPasswordEncoder được khuyến nghị?
   a. One-way Hash

BCrypt không mã hóa để giải mã lại.

123456
↓
BCrypt
↓
$2a$10$H1E7...

Không thể:

Hash
↓
123456
b. Tự sinh Salt

Cùng một mật khẩu:

encode("123456");
encode("123456");

Kết quả:

$2a$10$abc...
$2a$10$xyz...

Khác nhau hoàn toàn.

Chống Rainbow Table Attack

Nếu không có salt:

123456
→ HASH_A

Hacker có thể tra cứu sẵn.

Với BCrypt:

123456 + random salt

Hash luôn khác nhau.

c. Chậm có chủ đích

BCrypt được thiết kế để:

Hash mất vài chục đến vài trăm ms

Điều này khiến:

Brute Force Attack

trở nên rất tốn thời gian.

d. Được Spring Security hỗ trợ trực tiếp
@Bean
public PasswordEncoder passwordEncoder() {
return new BCryptPasswordEncoder();
}

Là chuẩn phổ biến nhất trong các ứng dụng Spring Boot hiện nay.

Phần 2 - Thiết kế kiến trúc xác thực
Sơ đồ luồng xác thực
+------------------+
|      Client      |
| Login Request    |
+--------+---------+
|
v
+------------------+
| Spring Security  |
| UsernamePassword |
| Authentication   |
| Filter           |
+--------+---------+
|
v
+------------------+
| Authentication   |
| Manager          |
+--------+---------+
|
v
+----------------------------+
| CustomUserDetailsService   |
+-------------+--------------+
|
v
+----------------------------+
| UserRepository             |
+-------------+--------------+
|
v
+----------------------------+
| Database (users table)     |
| username                   |
| password(hash)             |
| roles                      |
+-------------+--------------+
|
v
+----------------------------+
| UserDetails                |
+-------------+--------------+
|
v
+----------------------------+
| PasswordEncoder            |
| BCryptPasswordEncoder      |
+-------------+--------------+
|
|
matches(raw, hash)
|
+-------+-------+
|               |
v               v
Success          Failure
|               |
v               v
+-------------+   +-------------+
| Security    |   | Authentication
| Context     |   | Exception
+------+------+   +-------------+
|
v
Authorized Request
Sơ đồ Mermaid (graph TD)
Các thành phần chính
Thành phần	Nhiệm vụ
UsernamePasswordAuthenticationFilter	Nhận request đăng nhập
AuthenticationManager	Điều phối quá trình xác thực
CustomUserDetailsService	Lấy user từ database
UserRepository	Truy vấn bảng users
Database	Lưu username, password hash, roles
UserDetails	Thông tin người dùng cho Spring Security
BCryptPasswordEncoder	So sánh mật khẩu an toàn
SecurityContextHolder	Lưu thông tin người dùng đã xác thực
Kết luận

Trong kiến trúc Spring Security chuẩn:

UserDetailsService chịu trách nhiệm lấy người dùng từ database.
PasswordEncoder chịu trách nhiệm mã hóa và kiểm tra mật khẩu.
BCryptPasswordEncoder được khuyến nghị vì:
Hash một chiều.
Có Salt tự động.
Chống Rainbow Table.
Giảm hiệu quả Brute Force Attack.
Được hỗ trợ chính thức trong Spring Security.