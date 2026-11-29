# switch-string-hashcode

`switch` ifadesi `int`, `enum` ve `String` üzerinde çalışabilir, ama JVM bayt kodu seviyesinde yalnızca sayısal `tableswitch`/`lookupswitch` talimatlarını bilir; `String` doğrudan karşılaştırılamaz. Derleyici bu farkı, her `case` etiketinin `hashCode()` değerine göre dallanan ve ardından `equals()` ile doğrulayan iki aşamalı bir dönüşümle kapatır.

## Derleyicinin ürettiği iki aşamalı yapı

```java
String komut = "baslat";
switch (komut) {
    case "baslat" -> System.out.println("basladi");
    case "durdur" -> System.out.println("durduruldu");
    default -> System.out.println("bilinmiyor");
}
```

Bu kod derlendiğinde javac, önce `komut.hashCode()` değerini hesaplayıp bunu her `case` etiketinin önceden hesaplanmış `hashCode()` değeriyle eşleştiren bir `lookupswitch` üretir; hash eşleşirse ikinci adımda `komut.equals("baslat")` çağrılarak gerçek eşitlik doğrulanır. İki farklı `String`'in aynı `hashCode()`'a sahip olabileceği (`hash collision`) için `equals()` kontrolü atlanamaz; hash eşleşmesi sadece hangi `case` bloğunun denenmesi gerektiğini belirler.

## Neden bu iki adım gerekli

```java
// "Aa" ve "BB" aynı hashCode'a sahiptir: 2112
System.out.println("Aa".hashCode()); // 2112
System.out.println("BB".hashCode()); // 2112
```

Eğer derleyici sadece `hashCode()` eşleşmesine güvenseydi, `case "Aa":` bloğu yanlışlıkla `"BB"` değeri için de çalışabilirdi. Bu yüzden üretilen bayt kodu, hash eşleşen her olası `case` için ek bir `equals()` çağrısıyla gerçek dizge eşitliğini teyit eder; bu da `String` üzerinde `switch` kullanımının saf bir sayısal `switch`'ten biraz daha maliyetli ama güvenli olmasını sağlar.

## Dikkat edilmesi gerekenler

- `switch(komut)` ifadesinde `komut` `null` ise `NullPointerException` fırlatılır (klasik `switch` deyiminde); bu yüzden `null` kontrolü `switch`'ten önce yapılmalıdır.
- `case` etiketleri derleme zamanı sabiti (`compile-time constant`) olmak zorundadır; bir `String` değişkeni `case` etiketi olamaz.
- Çok fazla `case` dalı olan bir `String switch`, çok dallı bir `if-else equals()` zincirine göre genelde daha hızlıdır çünkü hash eşleşmeyen dallar `equals()` çağrısı yapılmadan elenir.

## Denemek için

```
jshell> "Aa".hashCode()
jshell> "BB".hashCode()
jshell> String s = "BB"; switch (s) { case "Aa" -> System.out.println("Aa bulundu"); case "BB" -> System.out.println("BB bulundu"); default -> System.out.println("yok"); }
```

Her iki dizgenin de `hashCode()` değeri `2112` olsa da çalıştırdığınızda `"BB bulundu"` yazdığını görürsünüz; bu da hash eşleşmesinin yalnızca ön eleme için kullanıldığını, nihai kararın `equals()` ile verildiğini doğrular.

[Kaynak: https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.11]
