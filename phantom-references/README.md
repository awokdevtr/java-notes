# Phantom References

`WeakReference` ve `SoftReference` ile bir nesnenin GC tarafından toplanıp toplanmadığını `get()` çağırarak anlayabilirsiniz, ama bu "sorgulama" modeli bir sorunu çözmez: nesne finalize edilmeden önce ona erişilebilmesi, henüz tam olarak ölmediği bir aşamada tekrar canlanmasına (resurrection) izin verir. `PhantomReference`, nesneye hiçbir zaman erişim vermeyerek bunu yapısal olarak engeller ve kaynak temizliğini `finalize()`'a güvenmeden, `ReferenceQueue` üzerinden deterministik bir şekilde haber verir.

## get() her zaman null döner

```java
ReferenceQueue<Resource> queue = new ReferenceQueue<>();
Resource resource = new Resource();
PhantomReference<Resource> ref = new PhantomReference<>(resource, queue);

resource = null;
System.gc();

System.out.println(ref.get()); // her zaman null
```

`WeakReference.get()` ve `SoftReference.get()` nesne hâlâ ulaşılabilirse onu döndürür, ama `PhantomReference.get()` her koşulda `null` döner; JVM bu kısıtlamayı bilerek koyar, çünkü nesne `phantom-reachable` duruma geldiğinde (yani finalize edilmiş ve tüm strong/soft/weak referanslar kaybolmuş olsa da) ona tekrar erişim vermek, az önce "temizlenmiş" bir nesnenin yeniden kullanılabilir hale gelmesi gibi tutarsız bir duruma yol açabilir. Bu yüzden `PhantomReference` bir değer taşımaz; yalnızca "bu nesne artık gerçekten gidiyor" bilgisini `ReferenceQueue`'ya düşürmek için bir işaretçi görevi görür.

## ReferenceQueue ile deterministik temizlik

```java
Thread cleaner = new Thread(() -> {
    while (true) {
        PhantomReference<?> ref = (PhantomReference<?>) queue.remove();
        releaseNativeHandle(trackedHandles.remove(ref));
        ref.clear();
    }
});
cleaner.setDaemon(true);
cleaner.start();
```

`queue.remove()` çağrısı, GC ilgili nesneyi finalize ettikten sonra kuyruğa koyduğu referansı bloklayarak bekler; böylece bir arka plan thread'i native handle veya dosya tanıtıcısı gibi JVM'in bilmediği kaynakları, nesne kesin olarak öldüğü anda serbest bırakabilir. Bu desen, kullanımdan kaldırılan `finalize()` metoduna kıyasla daha öngörülebilirdir çünkü finalizer thread'inin önceliği ve çalışma zamanı garantisi yoktur, oysa `ReferenceQueue` tüketimi uygulamanın kendi kontrolündedir. `java.lang.ref.Cleaner` API'si de perde arkasında tam olarak bu `PhantomReference` + `ReferenceQueue` deseni üzerine kuruludur.

## Dikkat edilmesi gerekenler

- `PhantomReference` oluşturulduktan sonra referansı elinizde tutmazsanız (örneğin bir koleksiyonda saklamazsanız), referansın kendisi de GC tarafından toplanabilir ve kuyruğa hiç düşmez; genelde `trackedHandles` gibi bir map'te referans nesnesine karşılık gelen kaynağı tutmak gerekir.
- Kuyruktan alınan referans üzerinde işiniz bittiğinde `clear()` çağırmak iyi bir pratiktir; aksi halde referans nesnesinin kendisi gereksiz yere bellekte kalabilir.
- Modern kodda çoğunlukla `PhantomReference`'ı doğrudan kullanmak yerine `java.lang.ref.Cleaner` tercih edilir; o da aynı mekanizmayı dahili olarak kullanır ama API'yi basitleştirir.

## Denemek için

```
jshell> var queue = new java.lang.ref.ReferenceQueue<Object>()
jshell> var obj = new Object()
jshell> var ref = new java.lang.ref.PhantomReference<>(obj, queue)
jshell> obj = null; System.gc()
jshell> queue.remove(1000)
```

`queue.remove(1000)` çağrısının bir süre sonra (GC'nin nesneyi işlemesiyle) referansın kendisini döndürdüğünü, ama `ref.get()`'in her zaman `null` kaldığını gözlemleyin.

[Kaynak: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ref/PhantomReference.html]
