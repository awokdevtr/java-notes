# Bitwise (`&`, `|`) ile Mantıksal (`&&`, `||`) Operatörlerin Farkı

Java'da `boolean` ifadeleri birleştirmek için iki ayrı operatör ailesi vardır: `&&`/`||` (koşullu/mantıksal) ve `&`/`|` (bitwise). İkisi de `boolean` operandlarla çalıştığında aynı doğruluk tablosunu üretir, ama aralarındaki fark sonucu değil, **sağ operandın ne zaman değerlendirildiğini** belirler. Sağ taraf bir metot çağrısı, `null` kontrolü veya yan etkisi olan bir ifade içerdiğinde bu fark `NullPointerException` ya da beklenmeyen yan etkilere yol açabilir.

## `&&`/`||` ile Kısa Devre (Short-Circuit) Değerlendirme

```java
String s = null;
if (s != null && s.length() > 0) {
    System.out.println("dolu");
}
```

`&&` operatörü sol operand `false` ise sağ operandı hiç değerlendirmez; aynı şekilde `||` sol operand `true` ise sağ tarafı atlar. Yukarıdaki örnekte `s != null` `false` olduğu için `s.length()` hiç çağrılmaz ve `NullPointerException` oluşmaz. Bu davranış `JLS` tarafından garanti edilir, yani sıralama (`null` kontrolünün önce gelmesi) güvenle bu kısa devreye dayandırılabilir.

## `&`/`|` ile Her İki Operandın Değerlendirilmesi

```java
String s = null;
boolean sonuc = (s != null) & checkAndLog(s);   // checkAndLog her zaman çağrılır

static boolean checkAndLog(String s) {
    System.out.println("kontrol ediliyor: " + s);
    return s != null && s.length() > 0;
}
```

`&` ve `|`, operandları `boolean` olduğunda da kısa devre yapmaz; her iki taraf koşulsuz olarak değerlendirilir. Bu yüzden `s != null` `false` olsa bile `checkAndLog(s)` çağrılır ve metot içinde `s` üzerinde güvenli bir `null` kontrolü yapılmadıkça hata riski doğar. Bu operatörler genelde bit düzeyinde tamsayı işlemleri (`maske & bit`) için tasarlanmıştır; `boolean` üzerinde kullanımları dilde geçerlidir ama niyeti gizleyen, hataya açık bir kod yazımıdır.

## Dikkat edilmesi gerekenler

- Sağ operandın yan etkisi (metot çağrısı, artırma/azaltma, `null` erişimi) varsa `&&`/`||` ile `&`/`|` arasındaki fark gözlemlenebilir hale gelir; yan etkisiz basit `boolean` ifadelerde ikisi aynı sonucu üretir.
- `&`/`|` operatörleri kısa devre yapmadığı için, bir koşul zincirinin sonraki adımları tüm operandların değerlendirilmesini **istediğiniz** nadir durumlarda (örn. birden fazla doğrulamanın hepsinin loglanması gerektiğinde) bilinçli olarak tercih edilebilir.
- `^` (bitwise XOR) operatörünün `boolean` için kısa devre yapan bir karşılığı yoktur, çünkü mantıksal XOR'da her iki operandın da bilinmesi zaten zorunludur.

## Denemek için

```
jshell> String s = null; s != null && s.length() > 0
jshell> boolean r = (s != null) & (s.length() > 0)
```

İlk satır `&&` sayesinde `s.length()` çağrılmadan `false` döner, ikinci satır `&` her iki operandı da değerlendirdiği için `s.length()` çağrılır ve `NullPointerException` fırlatılır.

[Kaynak: https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.23]
