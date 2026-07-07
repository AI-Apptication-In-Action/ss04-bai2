# BÀI HỌC/BÀI TẬP: SS04_HW02_PhamHuynhTienDat_PTIT-HCM-043
## BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

### 1. Nội dung Prompt sau khi tối ưu (Áp dụng cấu trúc 5 thành phần)

Dưới đây là Prompt đã được tối ưu hóa đầy đủ để gửi cho AI:

```markdown
Hãy đóng vai trò là một Chuyên gia gỡ lỗi Java (Java Debugger Expert). 

Tôi đang chạy thử nghiệm một lớp Java quản lý người dùng (UserManager) và gặp lỗi sập chương trình với dấu vết lỗi (Stack Trace) trên console dưới đây.

Mã nguồn gây lỗi (Java):
```java
import java.util.List;

public class UserManager {
    private List<String> users; 
   
    public void addUser(String user) {
        users.add(user); 
    }
}
```

Stack Trace xuất hiện ở Console:
```
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)
```

Nhiệm vụ & Ràng buộc:
1. Giải thích chi tiết nguyên nhân gốc rễ (Root Cause) gây ra lỗi NullPointerException dựa trên Stack Trace và mã nguồn trên.
2. Đề xuất cách sửa đổi mã nguồn an toàn nhất bằng cách khởi tạo danh sách users bằng ArrayList.
3. Giải pháp đề xuất phải bảo toàn tính bao đóng (Encapsulation) của lập trình hướng đối tượng (OOP) (giữ phạm vi truy cập của biến là private, quản lý việc thay đổi trạng thái danh sách thông qua các phương thức được kiểm soát).

Định dạng đầu ra:
- Phân tích nguyên nhân gốc rễ (Root Cause).
- Đoạn mã nguồn Java sau khi sửa đổi hoàn chỉnh nằm trong khối code markdown.
- Giải thích ngắn gọn về cách sửa chữa và làm thế nào để đảm bảo tính bao đóng.
```

---

### 2. Đoạn mã nguồn Java hoàn chỉnh và an toàn do AI sinh ra (sau khi chạy prompt trên)

Dưới đây là mã nguồn Java của class `UserManager` đã được gỡ lỗi và tối ưu hóa theo đúng các nguyên lý thiết kế OOP:

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class UserManager {
    // Khởi tạo danh sách bằng ArrayList để tránh NullPointerException khi gọi phương thức add.
    // Thuộc tính được khai báo là private và final để bảo toàn tính bao đóng và ngăn gán đè lại tham chiếu.
    private final List<String> users = new ArrayList<>();

    /**
     * Thêm người dùng mới vào danh sách.
     * Thực hiện kiểm tra biên để tránh việc thêm dữ liệu không hợp lệ (null).
     *
     * @param user tên người dùng cần thêm
     */
    public void addUser(String user) {
        if (user != null && !user.trim().isEmpty()) {
            users.add(user);
        }
    }

    /**
     * Lấy danh sách người dùng.
     * Sử dụng Collections.unmodifiableList để bảo toàn tính bao đóng (Encapsulation), 
     * ngăn chặn các lớp bên ngoài tự ý thay đổi (thêm/xóa) các phần tử trong danh sách trực tiếp.
     *
     * @return danh sách người dùng chỉ đọc (read-only list)
     */
    public List<String> getUsers() {
        return Collections.unmodifiableList(users);
    }
}
```

#### **Giải thích ngắn gọn:**
1. **Nguyên nhân gốc rễ (Root Cause):** Khai báo `private List<String> users;` chỉ khai báo một biến tham chiếu trỏ đến kiểu `List` nhưng giá trị mặc định của nó là `null` (chưa được khởi tạo vùng nhớ). Do đó, khi gọi phương thức `users.add(user)`, máy ảo Java (JVM) không tìm thấy đối tượng danh sách thực tế để thực hiện thao tác thêm phần tử, dẫn đến ngoại lệ `NullPointerException`.
2. **Khắc phục lỗi:** Khởi tạo danh sách bằng đối tượng cụ thể `new ArrayList<>()` ngay khi khai báo (hoặc trong hàm khởi tạo/constructor).
3. **Bảo toàn tính bao đóng (Encapsulation):**
   * Giữ thuộc tính `users` là `private` và thêm `final` để ngăn chặn các thay đổi tham chiếu từ bên ngoài và bên trong lớp.
   * Cung cấp phương thức `addUser(String user)` có kiểm tra giá trị null/rỗng trước khi chèn để bảo vệ tính toàn vẹn của dữ liệu.
   * Phương thức getter `getUsers()` trả về một `Collections.unmodifiableList(users)` (danh sách không thể chỉnh sửa) thay vì trả về trực tiếp tham chiếu của danh sách gốc. Điều này ngăn chặn mã nguồn bên ngoài gọi các lệnh thay đổi dữ liệu như `userManager.getUsers().clear()` hoặc `userManager.getUsers().add(...)` vượt qua tầm kiểm soát của lớp `UserManager`.
