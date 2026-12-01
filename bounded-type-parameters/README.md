# Generic Sınırlı Tip Parametreleri (Bounded Type Parameters)

Sınırsız bir generic tip parametresi (`<T>`) derleyici için sadece `Object`'tir; üzerinde `compareTo` veya `doubleValue` gibi bir metot çağrılamaz, çünkü derleyici `T`'nin hangi tipler olabileceği konusunda hiçbir garanti tutmaz. `extends` ile bir üst sınır (bound) tanımlamak, `T` için kabul edilecek tipleri kısıtlarken aynı zamanda o sınırın metotlarını `T` üzerinde çağırma hakkını derleyiciye verir. Bu, wildcard'ların (`? extends`/`? super`) metot *parametrelerindeki* değişkenliği ifade etmesinden farklıdır — bounded type parameter, metodun veya sınıfın kendi tip parametresini tanımlar.

## Tek sınır ile `Comparable` kısıtlaması

```java
static <T extends Comparable<T>> T max(List<T> list) {
    T result = list.get(0);
    for (T item : list) {
        if (item.compareTo(result) > 0) {
            result = item;
        }
    }
    return result;
}

max(List.of(3, 1, 4, 1, 5)); // 5
max(List.of("elma", "armut", "kiraz")); // "kiraz"
```

`T extends Comparable<T>` yazıldığında derleyici, `T` yerine geçecek her tipin `compareTo` metoduna sahip olacağını garanti eder ve metot gövdesinde `item.compareTo(result)` çağrısına izin verir. `extends` burada hem sınıf hem arayüz sınırları için kullanılır (Java'da `implements` anahtar kelimesi bound tanımında geçerli değildir). Sınır verilmeden yazılsaydı, `list.get(0).compareTo(...)` derleme hatası verirdi çünkü `Object` sınıfında `compareTo` yoktur.

## Birden fazla sınır (multiple bounds)

```java
interface Named {
    String name();
}

static <T extends Number & Named> void report(T value) {
    System.out.println(value.name() + ": " + value.doubleValue());
}
```

Bir tip parametresi `&` ile birden fazla sınıra bağlanabilir; en fazla bir sınıf olabilir ve o sınıf listenin en başında yer almalıdır, geri kalanlar arayüz olmalıdır. Bu sayede `T`, hem `Number`'ın hem `Named`'in metotlarını aynı anda kullanabilir. Sıralama rastgele değildir — `Named & Number` yazmak derleme hatasına yol açar çünkü sınıf her zaman önce gelmelidir.

## Dikkat edilmesi gerekenler

- `T extends Comparable<T>` yerine gerçek projelerde genelde `T extends Comparable<? super T>` tercih edilir; bu, `T`'nin bir üst sınıfının `compareTo` metodunu uyguladığı durumları da kapsar.
- Sınır sadece metot gövdesindeki erişimi etkiler, çağıranın geçirdiği gerçek tipi değiştirmez; derleme zamanı bir kontrattır, runtime'da erasure yine devreye girer.
- Sınıf tanımında da aynı sözdizimi geçerlidir: `class Box<T extends Number>` yalnızca `Number` alt tiplerini kabul eden bir kutu tanımlar.

## Denemek için

```
jshell> static <T extends Comparable<T>> T max(java.util.List<T> l) { T r = l.get(0); for (T i : l) if (i.compareTo(r) > 0) r = i; return r; }
jshell> max(java.util.List.of(3, 7, 2))
jshell> max(java.util.List.of("b", "z", "a"))
```

İlk çağrı `7` döner, ikincisi `"z"` döner; her iki durumda da `T`'nin `compareTo` metoduna sahip olması derleyici tarafından sınır sayesinde garanti edilmiştir.

[Kaynak: https://docs.oracle.com/javase/tutorial/java/generics/bounded.html]
