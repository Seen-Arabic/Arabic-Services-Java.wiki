# 💻 الاستخدام

### إزالة التشكيل

```java
import io.github.seen_arabic.arabic_services.ArabicServices;

public class Example {
    public static void main(String[] args) {
        System.out.println(ArabicServices.removeTashkeel("الخَيْلُ وَاللّيْلُ وَالبَيْداءُ تَعرِفُني"));
        // Output: الخيل والليل والبيداء تعرفني
    }
}
```

### إزالة التطويل

```java
import io.github.seen_arabic.arabic_services.ArabicServices;

public class Example {
    public static void main(String[] args) {
        System.out.println(ArabicServices.removeTatweel("كن جميـــلا ترى الوجــود جميـــــلا"));
        // Output: كن جميلا ترى الوجود جميلا
    }
}
```

### التحويل إلى العربية القديمة

```java
import io.github.seen_arabic.arabic_services.ArabicServices;

public class Example {
    public static void main(String[] args) {
        System.out.println(ArabicServices.textToOldArabic("الخَيْلُ وَاللّيْلُ وَالبَيْداءُ تَعرِفُني"));
        // Output: الحىل واللىل والٮىدا ٮعرڡٮى
    }
}
```

### التحويل إلى العربية القديمة وتشفير الكلمات المحظورة
[تصفح قائمة الكلمات المحظورة](https://github.com/Seen-Arabic/Arabic-Services-Java/blob/main/src/main/java/io/github/seen_arabic/arabic_services/Data.java)

```java
import io.github.seen_arabic.arabic_services.ArabicServices;

public class Example {
    public static void main(String[] args) {
        System.out.println(ArabicServices.toOldArabicAndTashfeerBannedWords("جيش العدو يقتل الأطفال"));
        // Output: چـێـݭ !ڵعـݚۉ ی۪ـڨـټل الاطڡال
    }
}
```

### التشفير

```java
import io.github.seen_arabic.arabic_services.ArabicServices;

public class Example {
    public static void main(String[] args) {
        System.out.println(ArabicServices.tashfeer("هذا النص مشفر"));
        // Output: هـۮو اڵـݔص مـݭفـݛ
    }
}
```

### تشفير الكلمات المحظورة
[تصفح قائمة الكلمات المحظورة](https://github.com/Seen-Arabic/Arabic-Services-Java/blob/main/src/main/java/io/github/seen_arabic/arabic_services/Data.java)

```java
import io.github.seen_arabic.arabic_services.ArabicServices;

public class Example {
    public static void main(String[] args) {
        System.out.println(ArabicServices.tashfeerBannedWords("جيش العدو يقتل الأطفال"));
        // Output: چـێـݭ !ڵعـݚۉ ی۪ـڨـټل الأطفال
    }
}
```

### الكلمة إلى حروفها

```java
import io.github.seen_arabic.arabic_services.ArabicServices;

public class Example {
    public static void main(String[] args) {
        System.out.println(ArabicServices.wordToLetters("شجرة"));
        // Output: شين جيم راء تاء_مربوطة
    }
}
```

### إزالة اللواحق

```java
import io.github.seen_arabic.arabic_services.ArabicServices;

public class Example {
    public static void main(String[] args) {
        System.out.println(ArabicServices.removeArabicAffixes("المدرسة"));
        // Output: مدرس
    }
}
```