# BÀI 2: Tối ưu Prompt

## 1. Nội dung Prompt sau khi tối ưu

“Bạn hãy đóng vai một **Chuyên gia gỡ lỗi Java (Java Debugger)** giàu kinh nghiệm, có khả năng đọc Stack Trace, xác định nguyên nhân gốc rễ và đề xuất cách sửa lỗi an toàn theo nguyên tắc OOP.

### Mục tiêu

Hãy phân tích lỗi `NullPointerException` trong đoạn mã Java bên dưới, xác định chính xác nguyên nhân gốc rễ (Root Cause) dựa trên mã nguồn và Stack Trace thực tế, sau đó cung cấp phiên bản mã nguồn đã sửa hoàn chỉnh.

### Ngữ cảnh

Mã nguồn hiện tại:

```java
import java.util.List;

public class UserManager {

    private List<String> users; // Danh sách chưa được khởi tạo

    public void addUser(String user) {
        users.add(user);
    }
}
```

Stack Trace thực tế:

```text
Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)
```

### Ràng buộc

1. Phải đọc và phân tích Stack Trace, không được suy đoán chung chung.
2. Phải giải thích rõ nguyên nhân gốc rễ khiến `users.add(user)` gây `NullPointerException`.
3. Cách sửa ưu tiên là khởi tạo danh sách bằng `ArrayList`.
4. Phải giữ thuộc tính `users` ở mức `private` để không phá vỡ tính bao đóng (Encapsulation).
5. Không cho phép code bên ngoài thay thế trực tiếp danh sách nội bộ.
6. Mã nguồn phải sạch, dễ hiểu và tương thích với Java 11 trở lên.
7. Có chú thích tiếng Việt tại các bước quan trọng.

### Định dạng đầu ra

Trình bày theo thứ tự:

1. Nguyên nhân gốc rễ của lỗi.
2. Giải thích cách sửa an toàn.
3. Mã nguồn Java hoàn chỉnh đã sửa trong khối code Markdown.”

---

## 2. Phản hồi AI sau khi chạy Prompt tối ưu

### Nguyên nhân gốc rễ

Thuộc tính:

```java
private List<String> users;
```

mới chỉ được khai báo nhưng chưa được khởi tạo đối tượng thực tế. Vì vậy, giá trị mặc định của `users` là:

```java
null
```

Khi phương thức:

```java
users.add(user);
```

được thực thi, chương trình đang cố gọi phương thức `add()` trên một tham chiếu `null`, dẫn đến:

```text
NullPointerException
```

Stack Trace cũng xác nhận trực tiếp nguyên nhân:

```text
because "this.users" is null
```

Dòng lỗi nằm tại:

```text
UserManager.addUser(UserManager.java:7)
```

### Cách sửa an toàn

Khởi tạo danh sách bằng `ArrayList` ngay bên trong lớp `UserManager` và tiếp tục giữ thuộc tính `users` là `private`. Cách này đảm bảo:

* `users` luôn có đối tượng hợp lệ trước khi gọi `add()`.
* Không phá vỡ tính đóng gói của OOP.
* Code bên ngoài không thể tự ý thay thế danh sách nội bộ.

### Mã nguồn Java hoàn chỉnh

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class UserManager {

    // Khởi tạo danh sách ngay khi đối tượng UserManager được tạo.
    // Giữ private để bảo vệ dữ liệu nội bộ theo nguyên tắc Encapsulation.
    private final List<String> users = new ArrayList<>();

    /**
     * Thêm người dùng mới vào danh sách.
     *
     * @param user tên người dùng cần thêm
     */
    public void addUser(String user) {

        // Kiểm tra dữ liệu đầu vào để tránh thêm giá trị null không hợp lệ.
        if (user == null) {
            throw new IllegalArgumentException(
                    "Tên người dùng không được null."
            );
        }

        // Danh sách users đã được khởi tạo nên không còn
        // xảy ra NullPointerException tại đây.
        users.add(user);
    }

    /**
     * Trả về danh sách chỉ đọc để code bên ngoài
     * không thể sửa trực tiếp dữ liệu nội bộ.
     *
     * @return danh sách người dùng không thể chỉnh sửa trực tiếp
     */
    public List<String> getUsers() {
        return Collections.unmodifiableList(users);
    }
}
```

## 3. Vì sao cách sửa này an toàn?

Việc khai báo:

```java
private final List<String> users = new ArrayList<>();
```

giải quyết đồng thời ba vấn đề:

* `new ArrayList<>()` bảo đảm danh sách không còn là `null`.
* `private` duy trì tính bao đóng.
* `final` ngăn thuộc tính `users` bị gán sang một danh sách khác sau khi khởi tạo.

Ngoài ra, phương thức:

```java
Collections.unmodifiableList(users)
```

giúp bên ngoài có thể xem danh sách nhưng không thể chỉnh sửa trực tiếp dữ liệu nội bộ.

## 4. Tóm tắt cấu trúc 5 thành phần trong Prompt

| Thành phần | Nội dung                                            |
| ---------- | --------------------------------------------------- |
| Vai trò    | Chuyên gia gỡ lỗi Java                              |
| Mục tiêu   | Tìm Root Cause và sửa `NullPointerException`        |
| Ngữ cảnh   | Mã nguồn `UserManager` + Stack Trace thực tế        |
| Ràng buộc  | Dùng `ArrayList`, giữ Encapsulation, không suy đoán |
| Định dạng  | Root Cause → cách sửa → code Java hoàn chỉnh        |

**Kết luận:** Prompt tối ưu giúp AI không chỉ “sửa lỗi” một cách chung chung mà phải dựa trên Stack Trace để xác định đúng nguyên nhân gốc rễ, sau đó cung cấp giải pháp an toàn và phù hợp với nguyên tắc OOP.
