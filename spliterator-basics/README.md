# spliterator-basics

`Iterator` bir koleksiyonu tek tek, baştan sona gezmeyi bilir ama bölünemez: `hasNext()`/`next()` çifti tek bir thread'in doğrusal ilerleyişine kilitlidir. Paralel `Stream`'lerin verimli çalışabilmesi için koleksiyonun parçalara ayrılıp her parçanın farklı bir thread'e verilmesi gerekir. `java.util.Spliterator` ("splitable iterator") tam olarak bunu yapar: hem sıradaki elemanı tüketir hem de kalan işi ikiye bölerek bir kısmını başka bir worker'a devredebilir.

## tryAdvance ile sırayla ilerleme

```java
List<String> names = List.of("ali", "veli", "ayse", "fatma");
Spliterator<String> sp = names.spliterator();

while (sp.tryAdvance(s -> System.out.println("işlendi: " + s))) {
    // tryAdvance eleman kalmayınca false döner
}
```

`tryAdvance`, `Iterator.next()`'in tek metotlu karşılığıdır: eleman varsa verilen `Consumer`'ı çağırıp `true`, yoksa `false` döner. `estimateSize()` kalan eleman sayısının (kesin olmayan) tahminini verir ve bölme kararını bu tahmin üzerinden alır. `characteristics()` ise `ORDERED`, `SIZED`, `DISTINCT` gibi bayraklarla kaynağın hangi garantileri sunduğunu Stream altyapısına bildirir.

## trySplit ile paralel bölünebilirlik

```java
Spliterator<Integer> source = IntStream.rangeClosed(1, 1000)
        .boxed().collect(Collectors.toList())
        .spliterator();

Spliterator<Integer> firstHalf = source.trySplit();
System.out.println("bölündü mü: " + (firstHalf != null));
System.out.println("kalan tahmini boyut: " + source.estimateSize());
```

`trySplit()`, kaynağın bir kısmını kapsayan yeni bir `Spliterator` döndürür ve orijinal nesneyi kalan kısımla sınırlar; daha fazla bölünemeyecek kadar küçüldüğünde `null` döner. `Stream.parallel()` arka planda tam olarak bunu yapar: iş parçacığı havuzundaki her worker, kendine düşen parçayı `trySplit()` ile ikiye ayırıp bir yarısını başka bir worker'a verir, böylece `fork/join` modeliyle iş dengeli dağılır.

## Ne zaman ise yarar

- Kendi veri yapınız için özel bir `Stream` kaynağı yazarken (`StreamSupport.stream(spliterator, parallel)`) `Spliterator`'ı implemente etmek zorunludur.
- `ArrayList`, `HashSet` gibi dizi/ağaç tabanlı yapılar boyutu bilinen (`SIZED`), verimli bölünen `Spliterator`'lar sağladığından paralel stream'lerde iyi ölçeklenir; `LinkedList` gibi bağlı yapılar bölünmesi pahalı olduğundan paralelleştirmeden az fayda görür.
- `characteristics()`'teki `IMMUTABLE`/`CONCURRENT` bayrakları, Stream'in kaynağı eş zamanlı değişime karşı ekstra kontrol yapıp yapmayacağını belirler.

## Denemek için

```
jshell> var sp = java.util.List.of(1, 2, 3, 4, 5, 6).spliterator()
jshell> var other = sp.trySplit()
jshell> sp.forEachRemaining(System.out::println)
jshell> other.forEachRemaining(System.out::println)
```

`trySplit()` çağrısından sonra `sp` ve `other`'ın birleşik içeriğinin orijinal altı elemanı (çakışmadan, sırayı bozmadan) kapsadığını görürsünüz.

[Kaynak: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Spliterator.html]
