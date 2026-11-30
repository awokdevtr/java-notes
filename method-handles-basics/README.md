# MethodHandle ile reflection'suz metot çağırma

Klasik reflection (`Method.invoke`), her çağrıda erişim kontrolü yapar, argümanları `Object[]`'e sarar ve JIT'in bu çağrıyı inline etmesini zorlaştırır. `java.lang.invoke.MethodHandle`, bir metodu bulurken erişim kontrolünü bir kere yapıp sonucu tip-güvenli, doğrudan çağrılabilir bir nesneye bağlar; JDK'nın kendi `invokedynamic` ve lambda altyapısı da bu mekanizmayı kullanır.

## Bir metodu bulup çağırma

```java
import java.lang.invoke.MethodHandle;
import java.lang.invoke.MethodHandles;
import java.lang.invoke.MethodType;

MethodHandles.Lookup lookup = MethodHandles.lookup();
MethodType signature = MethodType.methodType(int.class, String.class);
MethodHandle length = lookup.findVirtual(String.class, "indexOf", signature);

int index = (int) length.invoke("merhaba dünya", "dünya");
```

`findVirtual`, hedef metodun imzasını (`MethodType`) açıkça ister; bu yüzden aşırı yüklenmiş metotlar arasında belirsizlik olmaz. `invoke`, argüman ve dönüş tiplerini gerektiğinde otomatik dönüştürür (`int` yerine `Integer` verilebilir), bu yüzden derleme zamanında tip kontrolü yapılmaz.

## invoke ile invokeExact farkı

```java
MethodHandle handle = lookup.findVirtual(String.class, "concat", MethodType.methodType(String.class, String.class));

String a = (String) handle.invoke("ileri", (Object) "-geri");   // çalışır: argüman dönüştürülür
String b = (String) handle.invokeExact("ileri", "-geri");       // çalışır: imza tam eşleşiyor
```

`invokeExact`, `MethodHandle`'ın `MethodType`'ıyla çağrı anındaki argüman/dönüş tiplerinin bit bit aynı olmasını ister; en ufak bir uyumsuzlukta (örneğin `String` yerine `Object` bildirmek) derleme zamanında değil çalışma zamanında `WrongMethodTypeException` fırlatır. `invoke`, `asType` ile örtük bir tip dönüşümü uygulayarak bu katılığı gevşetir; bu yüzden çoğu kullanım `invoke`'u tercih eder, `invokeExact` ise performans kritik üretici kodda tercih edilir.

## Dikkat edilmesi gerekenler

- `MethodHandles.lookup()` çağrıldığı sınıfın erişim bağlamını taşır; bir `Lookup` nesnesini başka bir sınıfa aktarmak, o sınıfa kendi erişim haklarının ötesinde `private`/`protected` üyelere erişim izni vermiş olabilir.
- `MethodHandle` çağrıları derleme zamanında tip kontrolünden geçmez; `invoke`/`invokeExact`'e yanlış sayıda veya tipte argüman vermek derleme hatası değil, çalışma zamanı istisnasıdır.
- `findVirtual`/`findStatic`/`findConstructor` kontrollü istisnalar fırlatır (`NoSuchMethodException`, `IllegalAccessException`); genellikle statik bir blokta yakalanıp `ExceptionInInitializerError`'a çevrilir.

## Denemek için

```
jshell> import java.lang.invoke.*
jshell> var lookup = MethodHandles.lookup()
jshell> var mh = lookup.findVirtual(String.class, "toUpperCase", MethodType.methodType(String.class))
jshell> mh.invoke("merhaba")
```

Son satır `"MERHABA"` döner; `MethodHandle`, `String.toUpperCase()`'i reflection'daki `Object[]` sarmalama maliyeti olmadan doğrudan çağırır.

[Kaynak: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/invoke/MethodHandle.html]
