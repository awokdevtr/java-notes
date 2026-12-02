# Soft References

Bellekte tutmak isteyeceğiniz ama kritik olmayan veriler için -- örneğin yeniden hesaplanabilen bir görüntü önbelleği -- strong referans bellek baskısı altında bile nesneyi serbest bırakmaz ve `OutOfMemoryError`'a giden yolu açar. `WeakReference` ise tam tersi uçta durur: nesneyi başka strong referans kalmadığı anda bir GC döngüsünde hemen kaybeder, bu da sık kullanılan bir cache için gereksiz yeniden hesaplamaya yol açar. `SoftReference`, bu ikisinin arasında bir denge kurar.

## JVM bellek sıkışmadıkça tutar

```java
Object image = loadLargeImage();
SoftReference<Object> cache = new SoftReference<>(image);

image = null;
System.gc();

System.out.println(cache.get()); // genellikle hâlâ dolu
```

`SoftReference` içindeki nesneye GC tarafından yok sayılan bir referans tutar, tıpkı `WeakReference` gibi; ama JVM'in çöp toplayıcısı, bellek gerçekten sıkışmadığı sürece soft-reachable nesneleri toplamaktan kaçınır. Bu yüzden `System.gc()` çağrısından sonra bile `cache.get()` çoğu zaman nesneyi döndürmeye devam eder; nesne yalnızca heap doluyorsa ve `OutOfMemoryError` fırlatılmadan önce toplanır. Spesifikasyon kesin bir zamanlama garantisi vermez, ama JVM'ler tipik olarak `-Xmx` sınırına yaklaşıldığında tüm soft referansları temizlemeyi dener.

## Bellek-hassas bir cache

```java
Map<Key, SoftReference<Value>> cache = new ConcurrentHashMap<>();

Value cached = Optional.ofNullable(cache.get(key))
    .map(SoftReference::get)
    .orElseGet(() -> {
        Value v = computeExpensive(key);
        cache.put(key, new SoftReference<>(v));
        return v;
    });
```

Burada `cache` map'i `Value` nesnelerini doğrudan tutmaz, sadece onlara soft referans tutar; GC bellek baskısı altındayken bu değerleri toplayabilir ve bir sonraki erişimde `get()` `null` dönerek yeniden hesaplamayı tetikler. `WeakHashMap`'ten farklı olarak burada map anahtarları değil değerleri sarmalanmıştır, çünkü anahtarların kaybolması aramayı anlamsız kılar; sadece pahalı olan değerin GC baskısında silinmesi istenir.

## Dikkat edilmesi gerekenler

- `SoftReference` kritik kaynak temizliği (dosya, soket) için kullanılmaz; sadece yeniden üretilebilir, bellek-hassas veriler için uygundur.
- GC, soft referansları genelde son kullanılma zamanına (LRU benzeri bir politika) göre önceliklendirerek toplar, ama bu davranış JVM'e özgüdür ve spesifikasyonda garanti edilmez.
- Büyük ölçekli bellek-hassas cache ihtiyacı için `SoftReference`'ı elle yönetmek yerine `java.lang.ref.ReferenceQueue` ile birleştirip temizlenen girişleri map'ten de silmek, sızan referans anahtarlarını önler.

## Denemek için

```
jshell> var data = new byte[10_000_000]
jshell> var ref = new java.lang.ref.SoftReference<>(data)
jshell> data = null
jshell> System.gc(); ref.get() != null
```

Normal şartlarda bellek sıkışık değilse `ref.get()` hâlâ diziye işaret eder; aynı adımları `WeakReference` ile tekrarlarsanız `System.gc()` sonrası `get()` genellikle `null` döner.

[Kaynak: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ref/SoftReference.html]
