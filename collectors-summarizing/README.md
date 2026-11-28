# Collectors.summarizingInt ile tek geçişte istatistik

Bir listenin eleman sayısını, toplamını, ortalamasını, minimum ve maksimum değerini hesaplamak isteyince akla ilk gelen çözüm, aynı listeyi `count()`, `sum()`, `average()`, `min()`, `max()` için beş kere ayrı ayrı stream'den geçirmektir. Bu hem beş kat fazla iterasyon hem de okunması zor, tekrarlayan kod demektir. `Collectors.summarizingInt` (ve `long`/`double` karşılıkları) bu beş değeri tek bir terminal operasyonla, listeyi bir kez gezerek hesaplar.

## IntSummaryStatistics ile tüm metrikleri tek seferde almak

```java
record Order(String product, int quantity) {}

List<Order> orders = List.of(
    new Order("kalem", 12),
    new Order("defter", 3),
    new Order("silgi", 7)
);

IntSummaryStatistics stats = orders.stream()
    .collect(Collectors.summarizingInt(Order::quantity));

System.out.println(stats.getCount());   // 3
System.out.println(stats.getSum());     // 22
System.out.println(stats.getAverage()); // 7.333...
System.out.println(stats.getMin());     // 3
System.out.println(stats.getMax());     // 12
```

`summarizingInt`, verilen `ToIntFunction` ile her elemanı `int`'e dönüştürür ve bunları tek bir `IntSummaryStatistics` nesnesinde biriktirir. Bu nesne `count`, `sum`, `min`, `max`, `average` alanlarının hepsini aynı anda tutar; stream yalnızca bir kez, elemanlar üzerinde tek geçişte dolaşılır. `long` ve `double` değerler için `summarizingLong`/`summarizingDouble` ve karşılık gelen `LongSummaryStatistics`/`DoubleSummaryStatistics` kullanılır.

## groupingBy ile birlikte: gruplar bazında özet

```java
Map<String, IntSummaryStatistics> statsByProduct = orders.stream()
    .collect(Collectors.groupingBy(Order::product,
        Collectors.summarizingInt(Order::quantity)));
```

Burada `summarizingInt`, `groupingBy`'ın downstream collector'ı olarak kullanılır; her ürün grubu için kendi `IntSummaryStatistics`'ini üretir. Bu, hem gruplama hem de özetleme mantığının tek bir `collect` çağrısında birleştirilebildiğini gösterir.

## Dikkat edilmesi gerekenler

- `IntStream`, `LongStream`, `DoubleStream` üzerinde doğrudan `.summaryStatistics()` metodu da vardır; eğer zaten primitive bir stream'iniz varsa `Collectors.summarizingInt` yerine onu çağırmak gereksiz boxing'den kurtarır.
- Boş bir koleksiyon için `getMin()` `Integer.MAX_VALUE`, `getMax()` `Integer.MIN_VALUE` döner; `getCount() == 0` kontrolü yapılmadan bu değerler anlamlı sayılmamalıdır.
- `getAverage()` her zaman `double` döner, tam sayı bölme hatasına düşülmez.

## Denemek için

```
jshell> import java.util.stream.*
jshell> var nums = List.of(4, 9, 1, 7, 3)
jshell> nums.stream().collect(Collectors.summarizingInt(Integer::intValue))
```

Çıktıda tek bir `IntSummaryStatistics{count=5, sum=24, min=1, average=4.800000, max=9}` satırının tüm metrikleri birden verdiğini gözlemleyin.

[Kaynak: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/IntSummaryStatistics.html]
