# random-generator-interface

`java.util.Random` uzun süre tek rastgele sayı kaynağıydı, ama hem thread-safe olmak için senkronizasyon maliyeti taşıyor hem de tek bir algoritmaya (lineer eşcongruent) kilitliydi. Java 17 ile gelen `java.util.random.RandomGenerator` arayüzü, farklı algoritmaları (`Xoshiro256PlusPlus`, `L128X1024MixRandom` gibi) tek bir ortak sözleşme altında kullanılabilir hale getirir; artık koda hangi sınıfı kullandığını gömmek zorunda değilsiniz.

## Algoritmayı isimle seçme

```java
RandomGenerator rng = RandomGeneratorFactory.of("L64X128MixRandom").create();
int zar = rng.nextInt(1, 7);
double oran = rng.nextDouble();
```

`RandomGeneratorFactory.of(isim)` çağrısı, sınıf adını derleme zamanında bilmenize gerek kalmadan `ServiceLoader` üzerinden kayıtlı algoritmayı bulur. Böylece aynı kod tabanında "hızlı ama paylaşılmayan" bir üretici ile "paralel akışlara bölünebilen" bir üretici arasında, sadece string ismi değiştirerek geçiş yapabilirsiniz. `nextInt(1, 7)` gibi sınırlı aralık metotları da arayüze dahildir ve manuel `% 6 + 1` hesabına göre taraflı dağılım riskini ortadan kaldırır.

## Akış bölme ile paralel üretim

```java
RandomGenerator.StreamableGenerator rng =
    (RandomGenerator.StreamableGenerator) RandomGeneratorFactory.of("Xoshiro256PlusPlus").create();
rng.rngs(4).parallel().forEach(r -> System.out.println(r.nextLong()));
```

`StreamableGenerator` alt arayüzü, tek bir üreticiden birbirinden istatistiksel olarak bağımsız yeni üreticiler türeten `rngs(n)` metodunu sağlar. Bu, paralel stream'lerde her thread'in kendi üreticisine sahip olmasını, `ThreadLocalRandom` benzeri bir çözümü elle kurmadan sağlar.

## Dikkat edilmesi gerekenler

- `Random` sınıfı artık `RandomGenerator` arayüzünü de implemente eder, bu yüzden eski kod değişmeden çalışır; yeni kodun arayüze göre yazılması tavsiye edilir.
- Her algoritma `Splittable`, `Jumpable`, `Leapable` gibi farklı alt arayüzlerden sıfır veya daha fazlasını destekler; `RandomGeneratorFactory.all()` ile hangi algoritmanın hangi özelliği sağladığı sorgulanabilir.
- Kriptografik güvenlik gerekiyorsa bu arayüz değil `SecureRandom` kullanılmalıdır; `RandomGenerator` algoritmaları öngörülebilirlik açısından denetlenmemiştir.

## Denemek için

```
jshell> import java.util.random.*
jshell> RandomGeneratorFactory.all().map(f -> f.name()).sorted().forEach(System.out::println)
jshell> RandomGenerator rng = RandomGeneratorFactory.of("L64X128MixRandom").create()
jshell> rng.nextInt(1, 7)
```

Algoritma isimlerinin tam listesini gördükten sonra `nextInt(1, 7)` çağrısını birkaç kez tekrarlayarak her zaman `1`-`6` aralığında (üst sınır hariç) değer döndüğünü doğrulayabilirsiniz.

[Kaynak: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/random/RandomGenerator.html]
