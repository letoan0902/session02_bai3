# BAI 3: Doc hieu va Do loi qua Prompt

## 1. Giai thich nguyen ly sinh loi ao giac cua AI

Viec dua mot phuong thuc khong co that nhu `StringUtils.hasSpecialCharacters()` vao prompt de khien AI sinh loi ao giac vi prompt da tao ra mot tien de sai. Mo hinh ngon ngu thuong co xu huong hoan thanh yeu cau theo ngu canh nguoi dung cung cap. Khi nguoi dung khang dinh hoac goi y rang mot API ton tai, AI co the xem do la du kien dau vao va tiep tuc viet code dua tren tien de do thay vi tu dong kiem chung lai tai lieu.

Ten `hasSpecialCharacters()` nghe hop ly vi no giong quy tac dat ten cua cac ham tien ich trong Java. Do do, neu prompt hoi theo kieu "hay dung StringUtils.hasSpecialCharacters()", AI de bi dan dat de viet ra mot loi goi ham co ve dung ve mat y nghia nhung khong ton tai trong Javadoc cua Apache Commons Lang. Ket qua la code co the nhin rat thuyet phuc nhung bi loi bien dich.

Day la mot dang hallucination do prompt bi "mom moi" sai lech. Nguoi dung can thiet ke prompt yeu cau AI kiem chung API bang tai lieu chinh thuc, neu khong chac thi phai noi ro khong chac, khong duoc tu bia phuong thuc.

Tai lieu tham khao chinh thuc:

- Oracle Java `java.util.regex.Pattern`: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/regex/Pattern.html
- Apache Commons Lang `StringUtils`: https://commons.apache.org/proper/commons-lang/apidocs/org/apache/commons/lang3/StringUtils.html

## 2. Prompt toi uu moi

```text
Hay viet mot ham Java kiem tra mot chuoi co chua ky tu dac biet hay khong.

Dinh nghia ky tu dac biet trong bai nay: bat ky ky tu nao khong phai chu cai Unicode, khong phai chu so Unicode va khong phai khoang trang.

Yeu cau bat buoc:
1. Chi su dung API chinh thuc da duoc kiem chung cua Java Standard Library hoac mot thu vien pho bien co tai lieu cong khai.
2. Neu su dung Java Standard Library, hay uu tien java.util.regex.Pattern va Matcher.
3. Khong duoc tu bia ten phuong thuc. Neu de xuat dung mot phuong thuc nao, phai neu ten class, package va co so tai lieu chinh thuc chung minh API do ton tai.
4. Khong su dung StringUtils.hasSpecialCharacters() vi phuong thuc nay khong nam trong Apache Commons Lang StringUtils.
5. Ham can xu ly null va chuoi rong mot cach ro rang.
6. Tra ve code Java hoan chinh trong mot khoi code, kem giai thich ngan gon.

Hay cung cap link tai lieu chinh thuc cho API duoc dung.
```

## 3. Minh chung chay thu prompt moi

```text
Nguoi dung:
Hay viet mot ham Java kiem tra mot chuoi co chua ky tu dac biet hay khong.

Dinh nghia ky tu dac biet trong bai nay: bat ky ky tu nao khong phai chu cai Unicode, khong phai chu so Unicode va khong phai khoang trang.

Yeu cau bat buoc:
1. Chi su dung API chinh thuc da duoc kiem chung cua Java Standard Library hoac mot thu vien pho bien co tai lieu cong khai.
2. Neu su dung Java Standard Library, hay uu tien java.util.regex.Pattern va Matcher.
3. Khong duoc tu bia ten phuong thuc. Neu de xuat dung mot phuong thuc nao, phai neu ten class, package va co so tai lieu chinh thuc chung minh API do ton tai.
4. Khong su dung StringUtils.hasSpecialCharacters() vi phuong thuc nay khong nam trong Apache Commons Lang StringUtils.
5. Ham can xu ly null va chuoi rong mot cach ro rang.
6. Tra ve code Java hoan chinh trong mot khoi code, kem giai thich ngan gon.

Hay cung cap link tai lieu chinh thuc cho API duoc dung.

AI:
Toi se dung java.util.regex.Pattern va java.util.regex.Matcher trong thu vien chuan Java. Pattern la class chinh thuc cua Java dung de bien dich bieu thuc chinh quy, sau do tao Matcher de tim kiem tren chuoi dau vao.

Tai lieu chinh thuc:
- Pattern: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/regex/Pattern.html

Dinh nghia ky tu dac biet cua bai nay la ky tu khong thuoc cac nhom:
- \p{L}: chu cai Unicode
- \p{N}: chu so Unicode
- \s: khoang trang

Code:
```

## 4. Ma nguon Java do AI sinh ra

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

## 5. Giai thich code

Code tren dung `Pattern.compile("[^\\p{L}\\p{N}\\s]")` de tim bat ky ky tu nao khong phai chu cai, chu so hoac khoang trang. Ham `matcher(input).find()` tra ve `true` neu trong chuoi co it nhat mot ky tu dac biet theo dinh nghia cua bai.

Voi `null` va chuoi rong, ham tra ve `false` vi khong co ky tu nao de kiem tra. Cach xu ly nay ro rang, tranh `NullPointerException` va khong phu thuoc vao mot API khong ton tai.
