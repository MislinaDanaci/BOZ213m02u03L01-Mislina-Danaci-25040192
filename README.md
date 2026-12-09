# 3.2.8 LAB: Stack Sayma (CountingStack)

Bu proje, Python Nesne Yönelimli Programlama (OOP) kapsamında kalıtım (*inheritance*) ve kapsülleme (*encapsulation*) kavramlarını uygulamak amacıyla geliştirilmiş basit bir yığın (*stack*) uygulamasıdır.

## Proje Açıklaması

Temel `Stack` sınıfından miras alan `CountingStack` alt sınıfı, standart `push` ve `pop` işlemlerine ek olarak yığından kaç adet öğe çıkarıldığını (`pop` sayısını) takip eder.

### Sınıf Yapısı ve Metotlar
* **`__init__(self)`:** Üst sınıf olan `Stack` yapıcısını çağırır ve gizli (`private`) sayaç değişkenini (`__counter`) `0` olarak başlatır.
* **`pop(self)`:** Üst sınıfın `pop()` metodunu kullanarak en üstteki elemanı yığından çıkarır, sayacı `1` artırır ve çıkarılan değeri döndürür.
* **`get_counter(self)`:** O ana kadar gerçekleştirilen toplam `pop` işlemi sayısını döndürür.

## Çalıştırma

Kodu yerel ortamınızda çalıştırmak için terminalde dosya adıyla birlikte Python komutunu çalıştırın:

```bash
python main.py
```

### Beklenen Çıktı

```text
100
```
