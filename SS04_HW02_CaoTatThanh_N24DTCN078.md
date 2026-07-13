BÀI 2: Tối ưu Prompt
Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi
1. Phân tích vấn đề
Trong bài toán này, lớp PaymentProcessor bị lỗi NullPointerException khi chương trình gọi phương thức processPayment. Nguyên nhân là biến exchangeRates được khai báo là Map<String, Double> nhưng chưa được khởi tạo. Khi chương trình thực hiện dòng lệnh:

exchangeRates.get(currency);
thì Java cố gắng gọi phương thức get() trên một đối tượng đang là null, dẫn đến lỗi NullPointerException.

Prompt thô hiện tại:

Tôi bị lỗi NullPointerException ở PaymentProcessor, sửa hộ tôi.
Prompt này chưa tốt vì thiếu các thông tin quan trọng như mã nguồn đầy đủ, Stack Trace thực tế, dòng gây lỗi, yêu cầu phân tích nguyên nhân gốc rễ và ràng buộc kỹ thuật khi sửa code. Nếu chỉ đưa prompt ngắn như vậy, AI có thể đoán sai nguyên nhân hoặc đề xuất cách sửa không an toàn, ví dụ cho phép truy cập trực tiếp vào biến nội bộ, làm phá vỡ tính đóng gói của lập trình hướng đối tượng.

Vì vậy, cần tối ưu prompt theo cấu trúc 5 thành phần gồm: Vai trò, Bối cảnh, Dữ liệu đầu vào, Ràng buộc xử lý và Yêu cầu đầu ra.

2. Nội dung Prompt sau khi tối ưu
Hãy đóng vai trò là một Java Debugger chuyên nghiệp có kinh nghiệm xử lý lỗi trong dự án Spring Boot.

[Bối cảnh]
Tôi đang chạy thử nghiệm lớp PaymentProcessor trong một ứng dụng Java/Spring Boot. Chương trình bị sập khi xử lý thanh toán và console hiển thị lỗi NullPointerException.

[Mã nguồn gây lỗi]
import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException
        return amount * rate;
    }
}

[Stack Trace thực tế]
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)

[Yêu cầu phân tích]
1. Hãy đọc Stack Trace và chỉ ra dòng code gây lỗi.
2. Giải thích nguyên nhân gốc rễ (Root Cause) của lỗi NullPointerException.
3. Không chỉ sửa lỗi tạm thời, hãy đề xuất cách sửa an toàn nhất cho môi trường production.
4. Khởi tạo map bằng ConcurrentHashMap để an toàn hơn trong môi trường có thể có nhiều luồng truy cập.
5. Không phá vỡ tính bao đóng (Encapsulation) của OOP: không để biến exchangeRates public, không trả trực tiếp Map nội bộ ra bên ngoài.
6. Bổ sung kiểm tra dữ liệu đầu vào: currency không được null/rỗng, amount phải lớn hơn 0, currency phải tồn tại trong bảng tỷ giá.

[Yêu cầu đầu ra]
- Giải thích lỗi theo từng bước ngắn gọn, dễ hiểu.
- Cung cấp mã nguồn Java hoàn chỉnh đã sửa.
- Mã nguồn nên có phương thức thêm/cập nhật tỷ giá nhưng vẫn bảo vệ dữ liệu nội bộ.
- Nếu dữ liệu đầu vào không hợp lệ, hãy ném IllegalArgumentException với thông báo rõ ràng.
3. Mã nguồn Java đã sửa hoàn chỉnh và giải thích lỗi do AI sinh ra
3.1. Giải thích lỗi
Stack Trace cho biết lỗi xảy ra tại dòng:

PaymentProcessor.processPayment(PaymentProcessor.java:7)
Cụ thể, chương trình đang gọi:

exchangeRates.get(currency)
Tuy nhiên, biến exchangeRates chưa được khởi tạo nên giá trị của nó là null. Vì vậy, khi gọi phương thức get() trên null, Java ném ra NullPointerException.

Cách sửa an toàn là:

Khởi tạo exchangeRates ngay khi khai báo hoặc trong constructor.
Dùng ConcurrentHashMap để an toàn hơn trong tình huống nhiều luồng cùng truy cập.
Giữ exchangeRates là private để đảm bảo tính đóng gói.
Không trả trực tiếp Map nội bộ ra ngoài.
Bổ sung validation cho currency, amount và trường hợp không tìm thấy tỷ giá.
3.2. Mã nguồn Java hoàn chỉnh
import java.util.Map;
import java.util.Objects;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();
    }

    public PaymentProcessor(Map<String, Double> initialExchangeRates) {
        this.exchangeRates = new ConcurrentHashMap<>();

        if (initialExchangeRates != null) {
            initialExchangeRates.forEach(this::updateExchangeRate);
        }
    }

    public void updateExchangeRate(String currency, double rate) {
        validateCurrency(currency);

        if (rate <= 0) {
            throw new IllegalArgumentException("Exchange rate must be greater than 0.");
        }

        exchangeRates.put(currency.trim().toUpperCase(), rate);
    }

    public double processPayment(String currency, double amount) {
        validateCurrency(currency);

        if (amount <= 0) {
            throw new IllegalArgumentException("Payment amount must be greater than 0.");
        }

        String normalizedCurrency = currency.trim().toUpperCase();
        Double rate = exchangeRates.get(normalizedCurrency);

        if (rate == null) {
            throw new IllegalArgumentException(
                    "Exchange rate not found for currency: " + normalizedCurrency
            );
        }

        return amount * rate;
    }

    public boolean hasExchangeRate(String currency) {
        validateCurrency(currency);
        return exchangeRates.containsKey(currency.trim().toUpperCase());
    }

    private void validateCurrency(String currency) {
        if (currency == null || currency.trim().isEmpty()) {
            throw new IllegalArgumentException("Currency must not be null or empty.");
        }
    }
}
3.3. Ví dụ sử dụng
public class Main {

    public static void main(String[] args) {
        PaymentProcessor processor = new PaymentProcessor();

        processor.updateExchangeRate("USD", 24500);
        processor.updateExchangeRate("EUR", 26500);

        double result = processor.processPayment("USD", 100);

        System.out.println("Converted amount: " + result);
    }
}
4. Kết luận
Prompt tối ưu giúp AI không chỉ sửa lỗi NullPointerException một cách máy móc, mà còn buộc AI phải phân tích Stack Trace, xác định Root Cause, đưa ra cách sửa an toàn và bảo vệ tính đóng gói của OOP. Trong môi trường production, việc khởi tạo dữ liệu đúng cách, kiểm tra đầu vào và không expose dữ liệu nội bộ là rất quan trọng để tránh lỗi runtime và giảm rủi ro bảo trì hệ thống.