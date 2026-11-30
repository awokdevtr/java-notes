# OptionalInt, OptionalLong, OptionalDouble

`IntStream.average()` gibi bir terminal operasyon `Optional<Integer>` değil `OptionalDouble` döndürür. Bu kasıtlı bir tasarım kararıdır: `Optional<T>` kullanmak, içindeki primitive değeri her seferinde `Integer`/`Long`/`Double` nesnesine kutulamayı (autoboxing) gerektirir. Milyonlarca elemanlı bir stream'de bu gereksiz nesne üretimi anlamlı bir performans maliyetine dönüşür; `OptionalInt`, `OptionalLong` ve `OptionalDouble`, değeri kutulamadan tutan özel amaçlı, primitive tabanlı karşılıklardır.

## Stream terminal operasyonlarından dönen primitive Optional'lar

```java
IntStream sayilar = IntStream.of(3, 7, 2, 9, 4);

OptionalInt enBuyuk = sayilar.max();
System.out.println(enBuyuk.isPresent() ? enBuyuk.getAsInt() : "stream bos");

OptionalDouble ortalama = IntStream.of(3, 7, 2, 9, 4).average();
double sonuc = ortalama.orElse(0.0);
```

`getAsInt()`, `getAsLong()` ve `getAsDouble()`, `Optional.get()`'in primitive karşılıklarıdır ve değer yoksa aynı şekilde `NoSuchElementException` fırlatır. `orElse` burada da çalışır ama `Integer`/`Double` gibi bir kutulu tip döndürmez; primitive bir değer döner, böylece zincirin sonuna kadar boxing hiç devreye girmez. `average()` her zaman `OptionalDouble` döndürür çünkü boş bir stream'in ortalaması tanımsızdır ve sonuç tipi `int`/`long` olsa bile bölme işlemi `double` üretir.

## Optional<T> ile değiştirilebilirlik, metot imzasıyla değil

```java
OptionalInt a = IntStream.empty().max();
Optional<Integer> b = Optional.empty();

// a.map(...) yoktur; OptionalInt'in kendi map/filter/flatMap metodu yok
int deger = a.orElseGet(() -> -1);
```

`OptionalInt`, `OptionalLong` ve `OptionalDouble`, `Optional<T>` ile aynı arayüzü (`Optional` arabirimini) paylaşmaz; birbirinden bağımsız, ilişkisiz sınıflardır ve `Optional<T>`'nin sahip olduğu `map`, `filter`, `flatMap` gibi zincirleme metotları yoktur. Yalnızca `isPresent()`, `isEmpty()`, `orElse()`, `orElseGet()`, `orElseThrow()`, `ifPresent()` gibi temel metotları sağlarlar; bu, API'nin bilinçli olarak sade tutulduğu, zincirleme dönüşüm gerekiyorsa önce `Optional<T>`'ye çevrilmesinin (`boxed()` + stream veya manuel dönüşüm) beklendiği anlamına gelir.

## Dikkat edilmesi gerekenler

- `IntStream`/`LongStream`/`DoubleStream` üzerindeki `min()`, `max()`, `average()`, `findFirst()`, `findAny()`, `reduce()` (parametresiz) gibi metotlar primitive `Optional` döndürür, genel `Optional<T>` değil.
- `OptionalInt.of(0)` (değer var, sıfır) ile `OptionalInt.empty()` (değer yok) birbirinden farklıdır; `isPresent()` kontrolü yapılmadan `getAsInt()` çağırmak bu ayrımı atlar ve riskli olur.
- Kendi API'nizi tasarlarken, bir metot yalnızca `int`/`long`/`double` döndürüyor ve bazen değer yoksa, kutulu `Optional<Integer>` yerine bu primitive varyantları kullanmak hem daha az nesne üretir hem de niyeti daha açık ifade eder.

## Denemek için

```
jshell> var ort = java.util.stream.IntStream.of(10, 20, 30).average()
jshell> ort.isPresent()
jshell> java.util.stream.IntStream.empty().max().orElse(-1)
```

Son satırda `max()` boş stream üzerinde çağrıldığı için boş bir `OptionalInt` döner ve `orElse(-1)` devreye girer.

[Kaynak: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/OptionalInt.html]
