# BÁO CÁO BÀI TẬP SESSION 08: TÁI CẤU TRÚC VÀ TỐI ƯU HÓA MÃ NGUỒN (CLEAN CODE)

## BÀI 3: Thực hành Refactor Clean Code - Refinement Process

### 1. Phân tích các lỗi vi phạm Clean Code
* **Arrow Code (Cấu trúc If lồng nhau):** Đoạn mã mắc lỗi "Arrow Anti-pattern", gây khó khăn cho việc đọc hiểu và bảo trì.
* **Bad Naming:** Tên biến `a`, `list` mang tính chung chung, không thể hiện ý nghĩa nghiệp vụ (Account, accountList).
* **Vi phạm nguyên tắc "Fail Fast":** Không kiểm tra null đầu vào ngay từ đầu (Guard Clauses), khiến code trở nên rườm rà.
* **Thiếu tính quan sát:** Không có bất kỳ cơ chế ghi log nào, khiến việc truy vết lỗi logic trong quá trình tính toán trở nên bất khả thi.

---

### 2. Chuỗi 3 lượt Prompt cải tiến (Refinement Chain)

* **Vòng 1 (Robustness):** "Bạn là chuyên gia Clean Code. Hãy refactor lớp `LedgerBalanceCalculator` bằng cách loại bỏ các cấu trúc `if-else` lồng nhau. Hãy sử dụng kỹ thuật 'Guard Clauses' để kiểm tra null và thực hiện 'Return Early'. Đổi tên các biến `list` thành `accounts`, `a` thành `account`."
* **Vòng 2 (Maintainability):** "Tối ưu hóa thuật toán trên bằng cách sử dụng Java 17 Stream API để lọc và cộng dồn dữ liệu. Hãy thêm annotation `@Transactional(readOnly = true)` để đánh dấu phương thức này chỉ đọc dữ liệu."
* **Vòng 3 (Logging & Context):** "Hoàn thiện mã nguồn theo phong cách Production: tích hợp thư viện Lombok `@Slf4j` để thay thế mọi logic in ấn (nếu có). Hãy log thông tin: 'Tổng số dư tài khoản được tính toán: {total}' và 'Số lượng tài khoản hợp lệ: {count}' sau khi tính toán xong."

---

### 3. Minh chứng thực thi từ AI

#### Mã nguồn Java hoàn chỉnh sau tối ưu


```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;
import java.util.Objects;

@Slf4j
public class LedgerBalanceCalculator {

    @Transactional(readOnly = true)
    public double calculateBranchBalance(List<Account> accounts, String branch, boolean activeOnly) {
        if (accounts == null || accounts.isEmpty()) {
            log.warn("Danh sách tài khoản trống hoặc null.");
            return 0.0;
        }

        List<Account> filteredAccounts = accounts.stream()
            .filter(Objects::nonNull)
            .filter(a -> a.getBranch().equals(branch))
            .filter(a -> !activeOnly || "ACTIVE".equals(a.getStatus()))
            .filter(a -> a.getBalance() > 0)
            .toList();

        double totalBalance = filteredAccounts.stream()
            .mapToDouble(Account::getBalance)
            .sum();

        log.info("Tính toán hoàn tất. Số lượng tài khoản hợp lệ: {}, Tổng số dư: {}", 
                 filteredAccounts.size(), totalBalance);

        return totalBalance;
    }
}