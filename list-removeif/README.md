# List.removeIf ile koşullu eleman silme

Bir koleksiyonu dolaşırken içinden eleman silmek, klasik `for-each` döngüsünde `ConcurrentModificationException` fırlatır; doğru yol `Iterator.remove()` çağırmaktır ama bu, basit bir koşul için bile fazlasıyla ayrıntılı kod gerektirir. `Collection.removeIf(Predicate)`, bu deseni tek satıra indirger ve koleksiyonun kendi iteratörünü güvenli şekilde yönetir.

## Temel kullanım

```java
List<Integer> numbers = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6, 7, 8));

numbers.removeIf(n -> n % 2 == 0);
// [1, 3, 5, 7]

List<String> words = new ArrayList<>(List.of("elma", "armut", "fil", "ayva"));
words.removeIf(w -> w.length() > 4);
// [fil, ayva]
```

`removeIf`, verilen `Predicate`'i her elemana uygular ve `true` dönen her elemanı koleksiyondan çıkarır; tüm kontrol ve silme işini tek metot çağrısı altında yapar. Dönüş değeri `boolean`'dır: en az bir eleman silindiyse `true`, koleksiyon hiç değişmediyse `false` döner. `ArrayList` gibi `RandomAccess` implementasyonlarında bu işlem tek geçişte, elemanları kaydırarak gerçekleşir.

## Neden normal döngü yerine bu kullanılmalı

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));

for (String s : list) {
    if (s.equals("b")) {
        list.remove(s); // ConcurrentModificationException fırlatır
    }
}
```

Bu kod, `for-each`'in arkasında kullandığı `Iterator`'ın `modCount` kontrolünden geçemediği için çalışma zamanında hata verir, çünkü liste iterasyon sırasında doğrudan değiştirilmiştir. `removeIf` ise iç iteratörü kendisi yönetip `modCount` tutarlılığını koruduğu için aynı işi güvenle yapar; `Iterator.remove()` de aynı soruna manuel bir çözümdür ama `removeIf` tek koşul için daha az kod gerektirir.

## Dikkat edilmesi gerekenler

- `removeIf`, `List` arayüzünün değil `Collection` arayüzünün bir default metodudur; dolayısıyla `Set` ve `Queue` implementasyonlarında da kullanılabilir.
- `List.of()` ile oluşturulan değişmez listelerde `removeIf` çağrısı `UnsupportedOperationException` fırlatır; önce `ArrayList` gibi değiştirilebilir bir koleksiyona kopyalanmalıdır.
- `Predicate` içinde koleksiyonun kendisini değiştiren bir yan etki olmamalı; `removeIf` zaten iterasyon ve silmeyi birlikte yönettiği için ek bir manuel silme hem gereksizdir hem de tutarsızlığa yol açabilir.

## Denemek için

```
jshell> var list = new java.util.ArrayList<>(List.of(1, 2, 3, 4, 5, 6))
jshell> list.removeIf(n -> n > 3)
jshell> list
```

Sonuçta `[1, 2, 3]` listesini ve `removeIf` çağrısının döndürdüğü `true` değerini görürsünüz.

[Kaynak: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collection.html#removeIf(java.util.function.Predicate)]
