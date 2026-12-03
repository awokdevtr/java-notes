# String.repeat()

Bir metni belirli sayıda tekrarlamak icin Java 11 oncesinde ya bir dongu ile `StringBuilder`'a ekleme yapmak ya da `String.join` ile dolduruimis bir dizi kullanmak gerekiyordu. Her iki yol da birkac satirlik bosa kod anlamina geliyordu. `String.repeat(int)`, bu islemi dilin kendi standart kutuphanesine tasiyarak tek bir metot cagrisina indirger.

## Temel kullanim

```java
String separator = "-".repeat(20);
String indent = " ".repeat(4) + "icerik";
System.out.println(separator);
System.out.println(indent);
```

`repeat(int count)`, cagrildigi `String`'i `count` kez art arda ekleyerek yeni bir `String` dondurur. Orijinal `String` degismez; `repeat` de diger tum `String` metotlari gibi `immutable` bir nesne uretir. `count` sifir oldugunda sonuc bos `String` (`""`) olur, mevcut metnin kendisi degil.

## Sinir durumlari

```java
"abc".repeat(0);   // ""
"abc".repeat(1);   // "abc" (ayni icerige sahip yeni bir String)
"abc".repeat(-1);  // IllegalArgumentException firlatir
```

`count` negatif oldugunda metot `IllegalArgumentException` firlatir; `null` kontrolu gibi bir durum yoktur cunku parametre `int` olup zaten null olamaz. Bos bir `String` uzerinde `repeat` cagirmak, `count` ne olursa olsun her zaman `""` dondurur. Bu kurallar `repeat`'i dongu yazarken unutulan sinir kontrollerinden kurtarir.

## Ne zaman ise yarar

- Konsol ciktisinda ayirici cizgi, girinti (`indent`) veya doldurma (`padding`) uretmek icin.
- Test verisi veya log formatlama gibi tekrarlanan sabit metin ihtiyaclarinda, `StringBuilder` dongusu kurmadan.
- Buyuk `count` degerleri icin dikkatli olunmali: `repeat`, ic yapida `StringBuilder` kullanimina esdeger bir tahsis yapar, dolayisiyla cok buyuk sayilarla `OutOfMemoryError` riski vardir.

## Denemek icin

```
jshell> "=".repeat(10)
jshell> "ab".repeat(3).length()
jshell> "x".repeat(0).isEmpty()
```

Ilk satir on karakterlik bir `=` dizisi, ikincisi `6` (uc kez tekrarlanan iki karakterlik metnin uzunlugu), ucuncusu `true` dondurur.

[Kaynak: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html#repeat(int)]
