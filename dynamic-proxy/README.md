# dynamic-proxy

Bazen bir arayüzü uygulayan bir sınıfı derleme zamanında hiç yazmadan, her metot çağrısını tek bir noktadan yakalayıp yönlendirmeniz gerekir: loglama, lazy-loading, güvenlik denetimi veya RPC gibi çapraz kesen (cross-cutting) davranışlar için proxy sınıfları elle yazmak tekrarlayıcı olurdu. Java'nın `java.lang.reflect.Proxy` sınıfı, çalışma zamanında bir veya daha fazla arayüzü uygulayan bir sınıfı dinamik olarak üretip, her çağrıyı tek bir `InvocationHandler`'a yönlendirmenizi sağlar.

## Proxy oluşturma ve çağrıyı yakalama

```java
interface Greeter {
    String greet(String name);
}

InvocationHandler handler = (proxy, method, args) -> {
    System.out.println("Çağrılan metot: " + method.getName());
    if (method.getName().equals("greet")) {
        return "Merhaba, " + args[0];
    }
    return null;
};

Greeter greeter = (Greeter) Proxy.newProxyInstance(
        Greeter.class.getClassLoader(),
        new Class<?>[] { Greeter.class },
        handler);

System.out.println(greeter.greet("Ayşe"));
```

`Proxy.newProxyInstance` gerçek bir `Greeter` implementasyonu olmadan, `greet` çağrıldığında `handler.invoke` metodunu tetikleyen bir nesne üretir; `method` parametresi hangi metodun çağrıldığını `Method` nesnesi olarak, `args` ise iletilen argümanları taşır. Bu mekanizma yalnızca `interface` tipleri için çalışır, `Proxy` sınıfın kendisi değil sadece verilen arayüzleri uygulayabilir; somut bir sınıfı proxy'lemek için CGLIB veya Byte Buddy gibi bytecode üretim kütüphaneleri gerekir.

## Gerçek nesneyi sarmalama (delegation)

```java
Greeter real = name -> "Gerçek selam: " + name;

InvocationHandler loggingHandler = (proxy, method, args) -> {
    long start = System.nanoTime();
    Object result = method.invoke(real, args);
    long elapsed = System.nanoTime() - start;
    System.out.println(method.getName() + " " + elapsed + " ns sürdü");
    return result;
};

Greeter timed = (Greeter) Proxy.newProxyInstance(
        Greeter.class.getClassLoader(),
        new Class<?>[] { Greeter.class },
        loggingHandler);
```

Burada `handler` gerçek işi `real` nesnesine `method.invoke(real, args)` ile devrediyor; yani proxy, orijinal davranışı değiştirmeden öncesine ve sonrasına kod ekleyen bir "sarmalayıcı" (wrapper) görevi görüyor. Spring'in AOP'si ve pek çok mocking kütüphanesi (Mockito'nun arayüz mock'ları gibi) bu tekniği temel alır.

## Ne zaman ise yarar

- Bir arayüzün birçok farklı uygulaması için ortak loglama, önbellekleme veya işlem (transaction) sınırı eklemek gerektiğinde, her uygulamayı elle değiştirmeden.
- Framework'lerin çalışma zamanında bilmediği arayüzler için generic davranış üretmesi gerektiğinde (örneğin ORM'lerin lazy-loading proxy'leri).
- `InvocationHandler.invoke` içinde fırlatılan checked exception'ların, arayüzdeki metodun `throws` bildirimiyle uyuşması gerektiğini unutmayın; aksi halde `UndeclaredThrowableException` sarmalanmış olarak fırlatılır.

## Denemek için

```
jshell> interface Greeter { String greet(String name); }
jshell> var h = (java.lang.reflect.InvocationHandler)(p, m, a) -> "Selam, " + a[0]
jshell> var g = (Greeter) java.lang.reflect.Proxy.newProxyInstance(Greeter.class.getClassLoader(), new Class<?>[]{Greeter.class}, h)
jshell> g.greet("Mehmet")
```

Son satırda `greet` metodunu hiç implemente etmediğiniz halde çağrının `handler`'a yönlendirildiğini ve döndürülen string'i göreceksiniz.

[Kaynak: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/reflect/Proxy.html]
