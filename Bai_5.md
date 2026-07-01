# BÀI 5: BÀI TẬP SÁNG TẠO - XÂY DỰNG WORKFLOW TÍCH HỢP

## 1. Thiết Kế Luồng Điểm Thưởng (Loyalty Points)

*   **Dữ liệu đầu vào (Input):**
    *   `orderAmount` (double): Tổng số tiền thanh toán của hóa đơn đơn hàng (VNĐ).
    *   `isWeekend` (boolean): Ngày mua hàng là Thứ 7 hoặc Chủ Nhật (true/false).
    *   `isVIP` (boolean): Khách hàng thuộc nhóm tài khoản VIP (true/false).
*   **Dữ liệu đầu ra (Output):**
    *   `loyaltyPoints` (int): Số điểm thưởng tích lũy tích hợp cuối cùng nhận được (làm tròn xuống).
*   **Quy tắc nghiệp vụ tính toán:**
    1.  *Tính điểm cơ bản:* Điểm cơ bản được quy đổi theo tỷ lệ cứ 100.000 VNĐ = 1 điểm. Phần dư nhỏ hơn 100.000 VNĐ bị bỏ đi (chia nguyên).
    2.  *Áp dụng nhân đôi cuối tuần:* Nếu `isWeekend` là true, nhân đôi điểm số cơ bản.
    3.  *Áp dụng ưu đãi VIP:* Nếu `isVIP` là true, cộng thêm 20% vào số điểm tích lũy sau bước 2.
    4.  *Chuyển đổi kiểu dữ liệu:* Kết quả được chuyển thành kiểu số nguyên (`int`) bằng phương pháp làm tròn xuống để đảm bảo khách hàng nhận đúng số điểm thực tế đạt điều kiện.

### Sơ đồ xử lý ASCII
```
      [Input: orderAmount, isWeekend, isVIP]
                        │
                        ▼
             ┌─────────────────────┐
             │   Tính điểm cơ bản  │ ──► basePoints = (int) (orderAmount / 100,000)
             └─────────────────────┘
                        │
                        ▼
             ┌─────────────────────┐
             │  Kiểm tra cuối tuần │ ──► Nếu true: points = basePoints * 2
             └─────────────────────┘     Nếu false: points = basePoints
                        │
                        ▼
             ┌─────────────────────┐
             │   Kiểm tra hạng VIP │ ──► Nếu true: finalPoints = points * 1.20
             └─────────────────────┘     Nếu false: finalPoints = points
                        │
                        ▼
             ┌─────────────────────┐
             │ Làm tròn và ép kiểu │ ──► Làm tròn xuống bằng (int) Math.floor()
             └─────────────────────┘
                        │
                        ▼
              [Output: loyaltyPoints]
```

---

## 2. Nội Dung Workflow/Mega-Prompt Đã Sử Dụng

```
Role:
Bạn là một AI Solution Architect kiêm Lead Developer tại TechShop.

Context:
TechShop muốn tung ra tính năng "Tính điểm thưởng tích lũy (Loyalty Points)". Yêu cầu nghiệp vụ sơ bộ gồm:
1. Tiêu 100.000 VNĐ = 1 điểm thưởng (Chia nguyên lấy phần chẵn).
2. Đơn hàng cuối tuần (Thứ 7, Chủ Nhật) được nhân đôi tổng điểm.
3. Khách hàng VIP được cộng thêm 20% vào điểm cuối cùng (sau khi tính ưu đãi khác).
Chúng tôi cần hiện thực hóa yêu cầu này thành mã nguồn chất lượng cao bằng Java 17.

Task:
Hãy thực hiện trọn gói quy trình phát triển sau:
1. Viết class LoyaltyPointsCalculator có phương thức calculatePoints(double orderAmount, boolean isWeekend, boolean isVIP). Phương thức phải thực hiện đúng logic nghiệp vụ trên, đồng thời ném ra ngoại lệ IllegalArgumentException nếu orderAmount < 0.
2. Thiết kế và viết Javadoc đầy đủ chuẩn hóa cho class và phương thức bằng tiếng Việt.
3. Viết class kiểm thử JUnit 5 LoyaltyPointsCalculatorTest bao phủ 100% các kịch bản kiểm thử:
   - Đơn hàng ngày thường, khách thường.
   - Đơn hàng ngày thường, khách VIP.
   - Đơn hàng cuối tuần, khách thường.
   - Đơn hàng cuối tuần, khách VIP.
   - Biên lỗi: Đơn hàng nhỏ hơn 100.000 VNĐ.
   - Biên lỗi: Đơn hàng âm (ném ngoại lệ IllegalArgumentException).

Constraints:
- Điểm thưởng trả về bắt buộc là kiểu số nguyên 'int'.
- Phần chiết khấu VIP 20% được làm tròn xuống dạng số nguyên để giữ tính nhất quán.
- Viết mã nguồn Java 17 sạch, tối ưu.

Output Format:
Mô tả cuộc hội thoại hoàn chỉnh (Text Log) dạng:
[USER PROMPT]: Nội dung yêu cầu.
[AI RESPONSE]: Mã nguồn class và mã nguồn test case hoàn chỉnh.
```

---

## 3. Kiểm Chứng Thực Tế (Text Log Cuộc Hội Thoại)

```text
[USER PROMPT]:
Bạn là một AI Solution Architect kiêm Lead Developer tại TechShop.
Hãy viết class LoyaltyPointsCalculator tính điểm tích lũy:
- Tiêu 100.000 VNĐ = 1 điểm.
- Cuối tuần nhân đôi điểm.
- Khách VIP được cộng thêm 20% điểm cuối cùng.
- Ném IllegalArgumentException nếu số tiền âm.
- Điểm trả về là kiểu int.
Viết kèm class JUnit 5 test đầy đủ kịch bản bao gồm cả biên lỗi (đơn hàng âm, đơn hàng < 100k).

[AI RESPONSE]:
Chào bạn, dưới đây là thiết kế giải pháp và mã nguồn hoàn chỉnh cho tính năng Loyalty Points đáp ứng đúng các yêu cầu nghiệp vụ của TechShop.

### Lớp Tính Điểm Thưởng: LoyaltyPointsCalculator.java

package com.techshop.loyalty;

/**
 * Bộ tính điểm thưởng tích lũy (Loyalty Points) dành cho hệ thống TechShop.
 */
public class LoyaltyPointsCalculator {

    /**
     * Tính điểm thưởng tích lũy dựa trên giá trị hóa đơn, thời gian mua hàng và phân hạng khách hàng.
     *
     * @param orderAmount Tổng số tiền thanh toán của hóa đơn đơn hàng (VNĐ).
     * @param isWeekend   Có phải ngày cuối tuần (Thứ Bảy, Chủ Nhật) hay không.
     * @param isVIP       Khách hàng có thuộc hạng VIP hay không.
     * @return Số điểm thưởng tích lũy cuối cùng của khách hàng (dạng số nguyên).
     * @throws IllegalArgumentException Nếu tổng số tiền đơn hàng nhỏ hơn 0.
     */
    public int calculatePoints(double orderAmount, boolean isWeekend, boolean isVIP) {
        if (orderAmount < 0) {
            throw new IllegalArgumentException("Giá trị đơn hàng không được nhỏ hơn 0.");
        }

        // Bước 1: Tính điểm tích lũy cơ bản (100.000 VNĐ = 1 điểm)
        int points = (int) (orderAmount / 100000);

        // Bước 2: Nhân đôi điểm số nếu mua vào ngày cuối tuần
        if (isWeekend) {
            points = points * 2;
        }

        // Bước 3: Cộng thêm 20% điểm nếu khách hàng thuộc phân hạng VIP
        if (isVIP) {
            // Nhân với 1.2 và làm tròn xuống kiểu int
            points = (int) Math.floor(points * 1.2);
        }

        return points;
    }
}

### Lớp Kiểm Thử JUnit 5: LoyaltyPointsCalculatorTest.java

package com.techshop.loyalty;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import static org.junit.jupiter.api.Assertions.*;

@DisplayName("Kiểm thử bộ tính điểm thưởng LoyaltyPointsCalculator")
class LoyaltyPointsCalculatorTest {

    private LoyaltyPointsCalculator calculator;

    @BeforeEach
    void setUp() {
        calculator = new LoyaltyPointsCalculator();
    }

    @ParameterizedTest(name = "Đơn hàng {0} VNĐ, Cuối tuần: {1}, VIP: {2} -> Mong đợi: {3} điểm")
    @CsvSource({
        // Kịch bản thường: Ngày thường, khách thường
        "150000.0, false, false, 1",
        "299000.0, false, false, 2",
        
        // Kịch bản VIP ngày thường: Cộng 20%
        "100000.0, false, true, 1",  // 1 điểm * 1.2 = 1.2 -> làm tròn xuống là 1
        "500000.0, false, true, 6",  // 5 điểm * 1.2 = 6
        
        // Kịch bản cuối tuần, khách thường: Nhân đôi điểm
        "100000.0, true, false, 2",
        "300000.0, true, false, 6",
        
        // Kịch bản cuối tuần, khách VIP: Nhân đôi rồi cộng 20%
        "100000.0, true, true, 2",   // 1 * 2 * 1.2 = 2.4 -> làm tròn xuống là 2
        "500000.0, true, true, 12",  // 5 * 2 * 1.2 = 12
        
        // Biên lỗi: Đơn hàng nhỏ hơn 100.000 VNĐ
        "99900.0, false, false, 0",
        "0.0, true, true, 0"
    })
    void testCalculatePointsSuccess(double orderAmount, boolean isWeekend, boolean isVIP, int expectedPoints) {
        int actualPoints = calculator.calculatePoints(orderAmount, isWeekend, isVIP);
        assertEquals(expectedPoints, actualPoints, "Tính điểm thưởng chưa chính xác theo nghiệp vụ.");
    }

    @Test
    @DisplayName("Ném IllegalArgumentException khi giá trị đơn hàng âm")
    void testCalculatePointsWithNegativeAmount() {
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            calculator.calculatePoints(-50000.0, false, false);
        });
        
        String expectedMessage = "Giá trị đơn hàng không được nhỏ hơn 0.";
        String actualMessage = exception.getMessage();
        
        assertTrue(actualMessage.contains(expectedMessage), "Thông điệp ngoại lệ không chính xác.");
    }
}
```
