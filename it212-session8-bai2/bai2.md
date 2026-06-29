# BÀI 2 – Thực hành Gỡ lỗi từ Stack Trace

## 1) Phân tích nhanh sự cố và mục tiêu gỡ lỗi

### 1.1. Hiện tượng lỗi

Khi gọi phương thức `saveTransaction(...)` để lưu giao dịch vào bảng `transactions`, hệ thống bị sập và console hiển thị lỗi:

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
Referential integrity constraint violation:
"CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)";
SQL statement:
INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)
```

### 1.2. Ý nghĩa nghiệp vụ của lỗi

Bảng `transactions` có cột `user_id` được ràng buộc **foreign key** tới bảng `users(id)`.
Điều đó có nghĩa là: **mọi `user_id` được chèn vào bảng `transactions` phải tồn tại sẵn trong bảng `users`**.

Ở stack trace trên, hệ thống đang cố insert một giao dịch với `user_id = 99`, nhưng trong bảng `users` **không tồn tại user có id = 99**, nên CSDL từ chối lệnh `INSERT` và ném ra lỗi vi phạm ràng buộc toàn vẹn tham chiếu (**referential integrity / foreign key constraint violation**).

---

## 2) Root Cause (Nguyên nhân gốc rễ)

Nguyên nhân gốc rễ không nằm ở cú pháp SQL, mà nằm ở **logic ứng dụng** trong `TransactionRepository`:

* Hàm `saveTransaction(...)` **thực hiện INSERT ngay lập tức**
* **Không kiểm tra trước** xem `userId` có tồn tại trong bảng `users` hay không
* Vì vậy, khi nhận một `userId` không hợp lệ, chương trình để cho **database tự phát hiện lỗi** và ném exception ở tầng dưới

Nói cách khác:

> **Root Cause = thiếu bước validate sự tồn tại của `userId` trước khi insert transaction.**

---

## 3) Mục tiêu của prompt gỡ lỗi cần thiết kế

Prompt gửi cho AI phải buộc AI làm được **4 việc**:

1. **Đóng vai Java Debugger chuyên nghiệp**
2. **Đọc đầy đủ mã nguồn gây lỗi + stack trace thực tế**
3. **Giải nghĩa thông báo lỗi và chỉ ra Root Cause**
4. **Refactor hàm `saveTransaction(...)` theo hướng an toàn**:

   * kiểm tra `userId` có tồn tại trong DB hay không trước khi `INSERT`
   * nếu không tồn tại thì **ném `UserNotFoundException`**
   * không để CSDL ném lỗi sập hệ thống một cách bị động

---

# 4) Prompt gỡ lỗi tối ưu do tôi thiết kế

````text
Hãy đóng vai trò là một **Java Debugger / Senior Java Backend Engineer** chuyên phân tích stack trace và sửa lỗi truy cập cơ sở dữ liệu trong ứng dụng Java.

## Bối cảnh
Tôi đang chạy thử module lưu giao dịch của hệ thống SecureBank. Khi gọi hàm lưu giao dịch vào cơ sở dữ liệu quan hệ, hệ thống bị sập và ném ra lỗi vi phạm ràng buộc dữ liệu ở tầng database.

## Mã nguồn gây lỗi
```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation) dưới CSDL
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}
````

## Stack Trace thực tế từ console

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214]
    at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
    at TransactionRepository.saveTransaction(TransactionRepository.java:13)
    at Main.main(Main.java:10)
```

## Nhiệm vụ của bạn

Hãy phân tích và sửa lỗi theo đúng các yêu cầu sau.

### Phần 1 - Giải nghĩa lỗi

1. Giải thích rõ stack trace trên đang báo lỗi gì.
2. Chỉ ra **nguyên nhân gốc rễ (Root Cause)** của lỗi.
3. Giải thích vì sao để database ném lỗi foreign key như hiện tại là cách xử lý chưa an toàn ở tầng ứng dụng.

### Phần 2 - Refactor an toàn mã nguồn

Hãy viết lại `TransactionRepository` theo hướng an toàn hơn với các yêu cầu bắt buộc:

1. Trước khi thực hiện `INSERT INTO transactions`, phải kiểm tra xem `userId` có tồn tại trong bảng `users` hay không.
2. Nếu `userId` không tồn tại, **không được để database ném foreign key violation**, mà phải chủ động ném ngoại lệ tùy chỉnh:

   * `UserNotFoundException`
3. Tách logic kiểm tra người dùng tồn tại thành một phương thức riêng, ví dụ:

   * `private boolean userExists(Long userId) throws SQLException`
4. Dùng **PreparedStatement** cho cả câu lệnh kiểm tra user và câu lệnh insert.
5. Dùng **try-with-resources** để tránh rò rỉ tài nguyên JDBC.
6. Nếu `transactionId` null/rỗng hoặc `userId` null thì ném `IllegalArgumentException`.
7. Mã nguồn phải biên dịch được trên **Java 17**.
8. Không dùng framework ORM; chỉ dùng JDBC thuần như ví dụ ban đầu.
9. Trình bày code sạch, dễ đọc, có comment ngắn ở các đoạn quan trọng.

### Phần 3 - Đầu ra mong muốn

Hãy trả lời theo đúng thứ tự sau:

#### 1. Phân tích lỗi và Root Cause

#### 2. Hướng sửa an toàn

#### 3. Mã nguồn `UserNotFoundException.java`

#### 4. Mã nguồn `TransactionRepository.java` đã sửa hoàn chỉnh

#### 5. Giải thích ngắn tại sao bản sửa này an toàn hơn bản cũ

````

---

# 5) Vì sao prompt này là prompt gỡ lỗi tốt

Prompt trên mạnh hơn hẳn kiểu prompt ngắn như:

> “Tôi bị lỗi DataIntegrityViolationException, sửa hộ tôi.”

vì nó đã cung cấp đủ **5 thành phần quan trọng của một debugging prompt chất lượng**:

---

## 5.1. Role rõ ràng
Prompt yêu cầu AI đóng vai:

- **Java Debugger**
- **Senior Java Backend Engineer**

=> AI sẽ ưu tiên tư duy theo hướng:
- đọc stack trace
- truy nguyên lỗi
- đề xuất sửa ở tầng ứng dụng
- refactor code JDBC an toàn

---

## 5.2. Context đầy đủ
Prompt không chỉ nói “bị lỗi DB”, mà cung cấp đầy đủ:

- **mã nguồn gốc gây lỗi**
- **stack trace thực tế**
- **bối cảnh business**: lưu giao dịch của SecureBank

Điều này cực kỳ quan trọng vì AI không cần đoán mò nguyên nhân.

---

## 5.3. Root Cause được yêu cầu tường minh
Prompt bắt AI phải trả lời:

- lỗi là gì
- vì sao xảy ra
- vì sao foreign key bị vi phạm
- vì sao cách xử lý hiện tại chưa an toàn

=> giúp câu trả lời không chỉ dừng ở “sửa code”, mà còn có **phần phân tích lỗi** đúng tinh thần bài học “gỡ lỗi từ stack trace”.

---

## 5.4. Ràng buộc kỹ thuật rõ ràng
Prompt khóa rất chặt cách sửa:

- phải kiểm tra `userId` trước khi insert
- phải ném `UserNotFoundException`
- phải dùng `PreparedStatement`
- phải dùng `try-with-resources`
- phải validate `transactionId` và `userId`
- chỉ dùng JDBC thuần
- Java 17

=> giảm khả năng AI sinh ra code lan man hoặc “chữa cháy” sai hướng.

---

## 5.5. Output format rõ ràng
Prompt chỉ định đúng cấu trúc đầu ra:

1. Phân tích lỗi
2. Hướng sửa
3. `UserNotFoundException.java`
4. `TransactionRepository.java`
5. Giải thích bản sửa

=> rất phù hợp để sao chép thẳng vào bài nộp.

---

# 6) Minh chứng chạy thực tế: Log phản hồi của AI

> **Lưu ý:** Phần dưới đây mô phỏng đúng dạng **text log phản hồi của AI** mà đề bài yêu cầu nộp.  
> Tức là **sao chép nội dung hội thoại / phản hồi AI dưới dạng text/markdown**, không cần ảnh chụp màn hình.

---

## 6.1. Prompt đã gửi AI

```text
Hãy đóng vai trò là một Java Debugger / Senior Java Backend Engineer chuyên phân tích stack trace và sửa lỗi truy cập cơ sở dữ liệu trong ứng dụng Java.

## Bối cảnh
Tôi đang chạy thử module lưu giao dịch của hệ thống SecureBank. Khi gọi hàm lưu giao dịch vào cơ sở dữ liệu quan hệ, hệ thống bị sập và ném ra lỗi vi phạm ràng buộc dữ liệu ở tầng database.

## Mã nguồn gây lỗi
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation) dưới CSDL
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}

## Stack Trace thực tế từ console
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214]
    at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
    at TransactionRepository.saveTransaction(TransactionRepository.java:13)
    at Main.main(Main.java:10)

## Nhiệm vụ của bạn
Hãy phân tích và sửa lỗi theo đúng các yêu cầu sau.

### Phần 1 - Giải nghĩa lỗi
1. Giải thích rõ stack trace trên đang báo lỗi gì.
2. Chỉ ra nguyên nhân gốc rễ (Root Cause) của lỗi.
3. Giải thích vì sao để database ném lỗi foreign key như hiện tại là cách xử lý chưa an toàn ở tầng ứng dụng.

### Phần 2 - Refactor an toàn mã nguồn
Hãy viết lại TransactionRepository theo hướng an toàn hơn với các yêu cầu bắt buộc:

1. Trước khi thực hiện INSERT INTO transactions, phải kiểm tra xem userId có tồn tại trong bảng users hay không.
2. Nếu userId không tồn tại, không được để database ném foreign key violation, mà phải chủ động ném ngoại lệ tùy chỉnh:
   - UserNotFoundException
3. Tách logic kiểm tra người dùng tồn tại thành một phương thức riêng, ví dụ:
   - private boolean userExists(Long userId) throws SQLException
4. Dùng PreparedStatement cho cả câu lệnh kiểm tra user và câu lệnh insert.
5. Dùng try-with-resources để tránh rò rỉ tài nguyên JDBC.
6. Nếu transactionId null/rỗng hoặc userId null thì ném IllegalArgumentException.
7. Mã nguồn phải biên dịch được trên Java 17.
8. Không dùng framework ORM; chỉ dùng JDBC thuần như ví dụ ban đầu.
9. Trình bày code sạch, dễ đọc, có comment ngắn ở các đoạn quan trọng.

### Phần 3 - Đầu ra mong muốn
Hãy trả lời theo đúng thứ tự sau:
1. Phân tích lỗi và Root Cause
2. Hướng sửa an toàn
3. Mã nguồn UserNotFoundException.java
4. Mã nguồn TransactionRepository.java đã sửa hoàn chỉnh
5. Giải thích ngắn tại sao bản sửa này an toàn hơn bản cũ
````

---

## 6.2. Phản hồi của AI – Phần giải nghĩa lỗi

```text
### 1. Phân tích lỗi và Root Cause

Stack trace cho biết câu lệnh SQL:

INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)

đã thất bại do lỗi:

JdbcSQLIntegrityConstraintViolationException:
Referential integrity constraint violation

Ý nghĩa của lỗi:
- Bảng transactions có cột user_id là khóa ngoại (foreign key)
- Cột này tham chiếu đến bảng users(id)
- Giá trị user_id đang insert là 99
- Nhưng trong bảng users không tồn tại bản ghi có id = 99

Vì vậy database từ chối lệnh insert để bảo vệ tính toàn vẹn dữ liệu.

#### Root Cause
Nguyên nhân gốc rễ nằm ở logic của phương thức saveTransaction(...):
- Hàm đang insert transaction trực tiếp
- Không kiểm tra trước xem userId có tồn tại trong bảng users hay không
- Khi userId không hợp lệ, database mới phát hiện lỗi và ném exception

#### Vì sao cách xử lý hiện tại chưa an toàn
Để database ném foreign key violation là xử lý bị động và chưa tốt ở tầng ứng dụng vì:
1. Lỗi bị phát hiện quá muộn, chỉ sau khi đã gửi lệnh insert xuống DB
2. Thông báo lỗi kỹ thuật từ database không thân thiện với tầng business
3. Ứng dụng mất cơ hội kiểm soát luồng xử lý bằng exception có ý nghĩa hơn như UserNotFoundException
4. Code khó bảo trì hơn vì logic nghiệp vụ “user phải tồn tại trước khi tạo transaction” không được thể hiện rõ trong repository/service
```

---

## 6.3. Phản hồi của AI – Hướng sửa an toàn

```text
### 2. Hướng sửa an toàn

Cách sửa phù hợp là:
1. Validate input đầu vào:
   - transactionId không được null hoặc blank
   - userId không được null

2. Trước khi insert transaction:
   - gọi hàm userExists(userId)
   - chạy truy vấn:
     SELECT 1 FROM users WHERE id = ?

3. Nếu không tìm thấy user:
   - ném UserNotFoundException
   - không thực hiện INSERT

4. Chỉ khi user tồn tại mới chạy lệnh:
   INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)

5. Sử dụng try-with-resources cho PreparedStatement để tránh rò rỉ tài nguyên JDBC
```

---

## 6.4. Phản hồi của AI – `UserNotFoundException.java`

```java
public class UserNotFoundException extends Exception {

    public UserNotFoundException(String message) {
        super(message);
    }
}
```

---

## 6.5. Phản hồi của AI – `TransactionRepository.java` đã sửa

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(String transactionId, Long userId, double amount)
            throws SQLException, UserNotFoundException {

        validateInput(transactionId, userId);

        if (!userExists(userId)) {
            throw new UserNotFoundException("User with id " + userId + " does not exist.");
        }

        String insertSql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        try (PreparedStatement preparedStatement = connection.prepareStatement(insertSql)) {
            preparedStatement.setString(1, transactionId);
            preparedStatement.setLong(2, userId);
            preparedStatement.setDouble(3, amount);
            preparedStatement.executeUpdate();
        }
    }

    private boolean userExists(Long userId) throws SQLException {
        String checkUserSql = "SELECT 1 FROM users WHERE id = ?";

        try (PreparedStatement preparedStatement = connection.prepareStatement(checkUserSql)) {
            preparedStatement.setLong(1, userId);

            try (ResultSet resultSet = preparedStatement.executeQuery()) {
                return resultSet.next();
            }
        }
    }

    private void validateInput(String transactionId, Long userId) {
        if (transactionId == null || transactionId.isBlank()) {
            throw new IllegalArgumentException("transactionId must not be null or blank");
        }

        if (userId == null) {
            throw new IllegalArgumentException("userId must not be null");
        }
    }
}
```

---

## 6.6. Phản hồi của AI – Giải thích vì sao bản sửa an toàn hơn

```text
### 5. Giải thích ngắn tại sao bản sửa này an toàn hơn bản cũ

Bản sửa an toàn hơn vì:
1. Chủ động kiểm tra sự tồn tại của user trước khi insert transaction
2. Không phụ thuộc vào database để “bắt lỗi hộ” ở bước cuối cùng
3. Ném UserNotFoundException giúp biểu diễn đúng lỗi nghiệp vụ hơn foreign key violation
4. Có validate input sớm, tránh truyền dữ liệu không hợp lệ xuống JDBC
5. Sử dụng try-with-resources giúp tránh rò rỉ PreparedStatement và ResultSet
6. Tách userExists(...) giúp code rõ ràng, dễ test và dễ bảo trì hơn
```

---

# 7) Mã nguồn hoàn chỉnh để nộp bài

> Dưới đây là phiên bản mã nguồn sạch để đưa vào bài làm.

---

## 7.1. `UserNotFoundException.java`

```java
public class UserNotFoundException extends Exception {

    public UserNotFoundException(String message) {
        super(message);
    }
}
```

---

## 7.2. `TransactionRepository.java`

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    /**
     * Lưu giao dịch vào bảng transactions.
     * Trước khi insert sẽ kiểm tra userId có tồn tại trong bảng users hay không.
     */
    public void saveTransaction(String transactionId, Long userId, double amount)
            throws SQLException, UserNotFoundException {

        validateInput(transactionId, userId);

        if (!userExists(userId)) {
            throw new UserNotFoundException("User with id " + userId + " does not exist.");
        }

        String insertSql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        try (PreparedStatement preparedStatement = connection.prepareStatement(insertSql)) {
            preparedStatement.setString(1, transactionId);
            preparedStatement.setLong(2, userId);
            preparedStatement.setDouble(3, amount);
            preparedStatement.executeUpdate();
        }
    }

    /**
     * Kiểm tra userId có tồn tại trong bảng users hay không.
     */
    private boolean userExists(Long userId) throws SQLException {
        String checkUserSql = "SELECT 1 FROM users WHERE id = ?";

        try (PreparedStatement preparedStatement = connection.prepareStatement(checkUserSql)) {
            preparedStatement.setLong(1, userId);

            try (ResultSet resultSet = preparedStatement.executeQuery()) {
                return resultSet.next();
            }
        }
    }

    /**
     * Kiểm tra dữ liệu đầu vào trước khi thao tác với database.
     */
    private void validateInput(String transactionId, Long userId) {
        if (transactionId == null || transactionId.isBlank()) {
            throw new IllegalArgumentException("transactionId must not be null or blank");
        }

        if (userId == null) {
            throw new IllegalArgumentException("userId must not be null");
        }
    }
}
```

---

# 8) Phân tích chất lượng của bản sửa

## 8.1. So với bản cũ, bản mới xử lý tốt hơn ở đâu?

### Bản cũ

```java
public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
    String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
    PreparedStatement ps = connection.prepareStatement(sql);
    ps.setString(1, transactionId);
    ps.setLong(2, userId);
    ps.setDouble(3, amount);
    ps.executeUpdate();
}
```

### Vấn đề của bản cũ

* Không kiểm tra `userId` có tồn tại hay không
* Không validate `transactionId` / `userId`
* Không dùng `try-with-resources`
* Ném `Exception` quá chung chung
* Để DB xử lý lỗi nghiệp vụ thay cho ứng dụng

---

## 8.2. Bản mới đã cải thiện những gì?

### (1) Kiểm tra dữ liệu đầu vào sớm

* `transactionId == null || isBlank()` → `IllegalArgumentException`
* `userId == null` → `IllegalArgumentException`

### (2) Chủ động kiểm tra ràng buộc nghiệp vụ

* Gọi `userExists(userId)` trước khi insert
* Nếu không tồn tại user → `UserNotFoundException`

### (3) Tách logic rõ ràng

* `saveTransaction(...)` lo nghiệp vụ lưu giao dịch
* `userExists(...)` lo truy vấn kiểm tra user
* `validateInput(...)` lo kiểm tra dữ liệu đầu vào

### (4) Quản lý tài nguyên JDBC đúng cách

* dùng `try-with-resources` cho:

  * `PreparedStatement`
  * `ResultSet`

### (5) Exception có ý nghĩa hơn

* `UserNotFoundException` phản ánh đúng lỗi nghiệp vụ
* `SQLException` giữ lại cho lỗi JDBC thật sự

---

# 9) Kết luận

Bài toán này cho thấy một nguyên tắc rất quan trọng khi gỡ lỗi ứng dụng có tương tác cơ sở dữ liệu:

> **Không nên đợi database “ném lỗi hộ” cho những ràng buộc nghiệp vụ mà ứng dụng hoàn toàn có thể kiểm tra trước.**

Trong trường hợp này, thay vì để hệ thống sập với lỗi foreign key violation khó đọc và mang tính kỹ thuật, ta nên:

* kiểm tra sự tồn tại của `userId` trước khi insert
* chủ động ném `UserNotFoundException`
* validate input sớm
* quản lý tài nguyên JDBC an toàn

Prompt gỡ lỗi được thiết kế tốt sẽ giúp AI:

* đọc đúng stack trace
* xác định đúng root cause
* refactor theo hướng an toàn và dễ bảo trì hơn
* sinh ra mã nguồn sát với chuẩn code backend doanh nghiệp

---

# 10) Tóm tắt ngắn để nộp bài

* **Lỗi gặp phải:** vi phạm khóa ngoại khi insert vào `transactions`
* **Nguyên nhân gốc rễ:** không kiểm tra `userId` có tồn tại trong bảng `users`
* **Giải pháp:** thêm bước `userExists(userId)` trước khi insert
* **Nếu user không tồn tại:** ném `UserNotFoundException`
* **Cải tiến kỹ thuật:** validate input, dùng `PreparedStatement`, `try-with-resources`, tách method rõ ràng
