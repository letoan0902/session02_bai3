# BÀI 3: Đọc hiểu và Dò lỗi qua Prompt

## 1. Giải thích nguyên lý sinh lỗi ảo giác của AI

Việc đưa một phương thức không có thật như `StringUtils.hasSpecialCharacters()` vào prompt dễ khiến AI sinh lỗi ảo giác vì prompt đã tạo ra một tiền đề sai. Mô hình ngôn ngữ thường có xu hướng hoàn thành yêu cầu theo ngữ cảnh người dùng cung cấp. Khi người dùng khẳng định hoặc gợi ý rằng một API tồn tại, AI có thể xem đó là dữ kiện đầu vào và tiếp tục viết code dựa trên tiền đề đó thay vì tự động kiểm chứng lại tài liệu.

Tên `hasSpecialCharacters()` nghe hợp lý vì nó giống quy tắc đặt tên của các hàm tiện ích trong Java. Do đó, nếu prompt hỏi theo kiểu "hãy dùng StringUtils.hasSpecialCharacters()", AI dễ bị dẫn dắt để viết ra một lời gọi hàm có vẻ đúng về mặt ý nghĩa nhưng không tồn tại trong Javadoc của Apache Commons Lang. Kết quả là code có thể nhìn rất thuyết phục nhưng bị lỗi biên dịch.

Đây là một dạng hallucination do prompt bị "mớm mồi" sai lệch. Người dùng cần thiết kế prompt yêu cầu AI kiểm chứng API bằng tài liệu chính thức; nếu không chắc thì phải nói rõ là không chắc, không được tự bịa phương thức.

Tài liệu tham khảo chính thức:

- Oracle Java `java.util.regex.Pattern`: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/regex/Pattern.html
- Apache Commons Lang `StringUtils`: https://commons.apache.org/proper/commons-lang/apidocs/org/apache/commons/lang3/StringUtils.html

## 2. Prompt tối ưu mới

```text
Hãy viết một hàm Java kiểm tra một chuỗi có chứa ký tự đặc biệt hay không.

Định nghĩa ký tự đặc biệt trong bài này: bất kỳ ký tự nào không phải chữ cái Unicode, không phải chữ số Unicode và không phải khoảng trắng.

Yêu cầu bắt buộc:
1. Chỉ sử dụng API chính thức đã được kiểm chứng của Java Standard Library hoặc một thư viện phổ biến có tài liệu công khai.
2. Nếu sử dụng Java Standard Library, hãy ưu tiên java.util.regex.Pattern và Matcher.
3. Không được tự bịa tên phương thức. Nếu đề xuất dùng một phương thức nào, phải nêu tên class, package và cơ sở tài liệu chính thức chứng minh API đó tồn tại.
4. Không sử dụng StringUtils.hasSpecialCharacters() vì phương thức này không nằm trong Apache Commons Lang StringUtils.
5. Hàm cần xử lý null và chuỗi rỗng một cách rõ ràng.
6. Trả về code Java hoàn chỉnh trong một khối code, kèm giải thích ngắn gọn.

Hãy cung cấp link tài liệu chính thức cho API được dùng.
```

## 3. Minh chứng chạy thử prompt mới

```text
Người dùng:
Hãy viết một hàm Java kiểm tra một chuỗi có chứa ký tự đặc biệt hay không.

Định nghĩa ký tự đặc biệt trong bài này: bất kỳ ký tự nào không phải chữ cái Unicode, không phải chữ số Unicode và không phải khoảng trắng.

Yêu cầu bắt buộc:
1. Chỉ sử dụng API chính thức đã được kiểm chứng của Java Standard Library hoặc một thư viện phổ biến có tài liệu công khai.
2. Nếu sử dụng Java Standard Library, hãy ưu tiên java.util.regex.Pattern và Matcher.
3. Không được tự bịa tên phương thức. Nếu đề xuất dùng một phương thức nào, phải nêu tên class, package và cơ sở tài liệu chính thức chứng minh API đó tồn tại.
4. Không sử dụng StringUtils.hasSpecialCharacters() vì phương thức này không nằm trong Apache Commons Lang StringUtils.
5. Hàm cần xử lý null và chuỗi rỗng một cách rõ ràng.
6. Trả về code Java hoàn chỉnh trong một khối code, kèm giải thích ngắn gọn.

Hãy cung cấp link tài liệu chính thức cho API được dùng.

AI:
Tôi sẽ dùng java.util.regex.Pattern và java.util.regex.Matcher trong thư viện chuẩn Java. Pattern là class chính thức của Java dùng để biên dịch biểu thức chính quy, sau đó tạo Matcher để tìm kiếm trên chuỗi đầu vào.

Tài liệu chính thức:
- Pattern: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/regex/Pattern.html

Định nghĩa ký tự đặc biệt của bài này là ký tự không thuộc các nhóm:
- \p{L}: chữ cái Unicode
- \p{N}: chữ số Unicode
- \s: khoảng trắng

Code:
```

## 4. Mã nguồn Java do AI sinh ra

```java
import java.util.regex.Pattern;

public final class SpecialCharacterChecker {
    private static final Pattern SPECIAL_CHARACTER_PATTERN =
            Pattern.compile("[^\\p{L}\\p{N}\\s]");

    private SpecialCharacterChecker() {
    }

    public static boolean containsSpecialCharacter(String input) {
        if (input == null || input.isEmpty()) {
            return false;
        }
        return SPECIAL_CHARACTER_PATTERN.matcher(input).find();
    }

    public static void main(String[] args) {
        System.out.println(containsSpecialCharacter("Hello World 123"));
        System.out.println(containsSpecialCharacter("Xin chao 2026"));
        System.out.println(containsSpecialCharacter("Hello@World"));
        System.out.println(containsSpecialCharacter("Gia: 100000"));
        System.out.println(containsSpecialCharacter(null));
        System.out.println(containsSpecialCharacter(""));
    }
}
```

## 5. Giải thích code

Code trên dùng `Pattern.compile("[^\\p{L}\\p{N}\\s]")` để tìm bất kỳ ký tự nào không phải chữ cái, chữ số hoặc khoảng trắng. Hàm `matcher(input).find()` trả về `true` nếu trong chuỗi có ít nhất một ký tự đặc biệt theo định nghĩa của bài.

Với `null` và chuỗi rỗng, hàm trả về `false` vì không có ký tự nào để kiểm tra. Cách xử lý này rõ ràng, tránh `NullPointerException` và không phụ thuộc vào một API không tồn tại.
