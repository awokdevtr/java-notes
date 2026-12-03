# Stream.peek() ile ara adımları gözlemleme

Uzun bir `Stream` zincirinde `filter`, `map`, `sorted` gibi adımlardan hangisinin elemanı elediğini veya nasıl dönüştürdüğünü görmek istediğinizde, zinciri parçalara bölüp ara değişkenlere atamak gerekir. `Stream.peek()` bu ihtiyacı, zinciri bozmadan her elemanı akış üzerinden geçerken bir kez görmenizi sağlayarak çözer; ama terminal operasyon olmadığı için nasıl ve ne zaman çalıştığı sık sık yanlış anlaşılır.

## Ara adımları loglama

```java
List<String> result = Stream.of("elma", "armut", "kiraz", "ayva")
    .peek(s -> System.out.println("ham: " + s))
    .filter(s -> s.length() > 4)
    .peek(s -> System.out.println("filtreden geçti: " + s))
    .map(String::toUpperCase)
    .toList();
```

`peek` aldığı `Consumer`'ı her elemana uygular ve elemanı değiştirmeden bir sonraki adıma iletir; yani sadece gözlemleme/yan etki (`side effect`) amaçlıdır, akışın veri tipini veya içeriğini değiştirmez. Önemli olan nokta, `peek` dahil tüm ara (`intermediate`) operasyonların `lazy` olmasıdır: zincir çalıştırılmaz, sadece tanımlanır. Gerçek çalışma, `toList()` gibi bir terminal operasyon çağrıldığında başlar ve her eleman tüm zincirden sırayla, eleman eleman geçer.

## peek terminal operasyon olmadan hiç çalışmaz

```java
Stream.of("a", "b", "c").peek(System.out::println); // hiçbir şey yazdırılmaz

Stream.of("a", "b", "c").peek(System.out::println).count(); // JDK sürümüne göre atlanabilir veya hiç çalışmayabilir
```

İlk satırda terminal operasyon olmadığı için `peek` dahil hiçbir ara adım tetiklenmez ve kod hiçbir çıktı üretmez; bu, stream'in `lazy` doğasını unutanları sıkça yanıltır. İkinci örnekte ise `count()` gibi bazı terminal operasyonlar, sonucu elemanları tek tek dolaşmadan (ör. koleksiyonun boyutundan) hesaplayabileceğini anladığında ara adımları tamamen atlayabilir; bu davranış JDK sürümüne göre değişebileceğinden `peek`'e güvenerek yan etki (loglama dışında state değiştirme gibi) üretmek güvenilir değildir.

## Dikkat edilmesi gerekenler

- `peek` yalnızca debug/loglama amaçlı kullanılmalıdır; elemanları değiştirmek veya dışarıdaki bir koleksiyona eklemek gibi iş mantığı `peek` içine yazılmamalıdır, bunun için `map` veya `forEach` kullanılır.
- Paralel stream'lerde `peek` çağrıları elemanların geldiği sırayla çalışmaz, bu yüzden sıralı loglama beklentisiyle paralel akışta `peek` kullanmak yanıltıcı sonuçlar verir.
- Üretim kodunda kalıcı bir `peek` çağrısı bırakmak yerine, debug bittiğinde kaldırılmalıdır; bazı statik analiz araçları yan etkili `peek` kullanımını zaten uyarı olarak işaretler.

## Denemek için

```
jshell> import java.util.stream.*
jshell> var sayilar = List.of(1, 2, 3, 4, 5)
jshell> sayilar.stream().peek(n -> System.out.println("gorulen: " + n)).filter(n -> n % 2 == 0).toList()
```

Çıktıda her sayının `peek` tarafından sırayla yazdırıldığını, ardından sadece çift sayıların listeye eklendiğini gözlemleyin.

[Kaynak: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html#peek(java.util.function.Consumer)]
