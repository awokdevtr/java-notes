# Collectors.reducing ile stream'i tek bir değere indirgeme

`stream.reduce(...)` zaten bir indirgeme sağlar, ama `groupingBy` gibi başka bir collector'ın içine downstream olarak gömülmek istendiğinde `reduce` terminal operasyonu kullanılamaz; o noktada bir `Collector` nesnesine ihtiyaç vardır. `Collectors.reducing`, aynı indirgeme mantığını bir `Collector` olarak paketler ve özellikle grup bazında özet çıkarmak için kullanılır.

## Temel kullanım: en yüksek fiyatlı ürünü grup bazında bulma

```java
record Product(String category, String name, double price) {}

List<Product> products = List.of(
    new Product("elektronik", "kulaklik", 450.0),
    new Product("elektronik", "fare", 120.0),
    new Product("kirtasiye", "kalem", 15.0),
    new Product("kirtasiye", "defter", 25.0)
);

Map<String, Optional<Product>> enPahali = products.stream()
    .collect(Collectors.groupingBy(
        Product::category,
        Collectors.reducing(BinaryOperator.maxBy(Comparator.comparingDouble(Product::price)))
    ));
// elektronik -> Optional[Product[kulaklik, 450.0]], kirtasiye -> Optional[Product[defter, 25.0]]
```

Tek argümanlı `reducing`, elemanları ikişer ikişer birleştiren bir `BinaryOperator` alır ve sonucu `Optional<T>` olarak döndürür; boş bir grup geldiğinde `Optional.empty()` üretir, bu yüzden `reduce`'un aksine `NoSuchElementException` riski yoktur. İki argümanlı `identity` + `BinaryOperator` aşırı yüklemesi ise çıplak bir değer döndürür ve boş grup için doğrudan `identity`'yi verir.

## Üç argümanlı sürüm: eşleme + indirgeme birlikte

```java
Map<String, Double> kategoriToplami = products.stream()
    .collect(Collectors.groupingBy(
        Product::category,
        Collectors.reducing(0.0, Product::price, Double::sum)
    ));
// elektronik -> 570.0, kirtasiye -> 40.0
```

Bu sürüm bir `mapper` (`Product::price`) ve bir `identity` (`0.0`) alır; önce her elemanı dönüştürür, sonra `BinaryOperator` ile birleştirir. `Collectors.summingDouble` ile aynı sonucu verir, ama `summingDouble` sadece toplama için özelleşmiştir; `reducing` ise çarpma, birleştirme veya başka herhangi bir ilişkisel operasyon için genelleştirilmiş bir araçtır.

## Dikkat edilmesi gerekenler

- `BinaryOperator` birleştirici *ilişkisel* (associative) olmalıdır; aksi halde paralel stream'lerde parçalar farklı sırayla birleştiğinde sonuç tutarsız olabilir.
- Tek argümanlı sürümün `Optional<T>` döndürmesi, `groupingBy` ile birleştiğinde her grup için ekstra bir `get()`/`orElse()` adımı gerektirir; bu genellikle `maxBy`/`minBy` collector'larıyla aynı tuzağı taşır.
- Basit toplama/sayma gibi yaygın durumlar için `summingInt`, `counting()` gibi özelleşmiş collector'lar daha okunaklıdır; `reducing` asıl değerini özel birleştirme mantığı (örneğin özel bir `max` kuralı) gerektiğinde gösterir.

## Denemek için

```
jshell> import java.util.stream.*
jshell> var words = List.of("elma", "armut", "kiraz", "uzum")
jshell> words.stream().collect(Collectors.reducing("", (a, b) -> a.length() >= b.length() ? a : b))
```

Çıktıda, boş `identity` ile başlayıp en uzun kelimeye indirgenen sonucu görebilirsiniz.

[Kaynak: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Collectors.html#reducing(java.util.function.BinaryOperator)]
