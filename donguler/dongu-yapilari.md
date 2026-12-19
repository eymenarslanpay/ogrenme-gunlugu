# C Dilinde for ve while Döngüleri

## Nerede karşılaştım?
youtubeda kodlamayla alakalı videolar izlerken, kullanıcıdan birden fazla veri alıp bunların toplamını ve ortalamasını hesaplayan bir mekanizmayla karşılaştım.

## Ne öğrendim?
Aynı işlemi belirli bir sayıda veya bir koşul sağlandığı sürece tekrar etmek için kodları alt alta kopyalamak yerine döngü yapıları kullanıldığını öğrendim. Tekrar sayısı önceden belliyse `for` döngüsü, tekrar sayısı bir koşula bağlıysa `while` döngüsü tercih ediliyor. Ayrıca döngünün sonsuza girmemesi için sayaç değişkeninin mutlaka güncellenmesi gerekiyor.

## Örnek
Aşağıdaki C programı, `for` döngüsü kullanarak 1'den 5'e kadar olan sayıların toplamını hesaplar ve ekrana yazdırır:

```c
#include <stdio.h>

int main() {
    int toplam = 0;

    for (int i = 1; i <= 5; i++) {
        toplam = toplam + i;
    }

    printf("1'den 5'e kadar olan sayilarin toplami: %d\n", toplam);
    return 0;
}
```
Çıktı:
`1'den 5'e kadar olan sayilarin toplami: 15`

## Kaynak
[W3Schools - C For Loop](https://www.w3schools.com/c/c_for_loop.php)
