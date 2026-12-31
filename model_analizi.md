# Görev 2: Model Analizi

## Doğru ve yanlış tahminler
| Örnek | Gerçek | Tahmin | Güven | Sonuç | Karar |
|---|---|---|---|---|---|
| 1 | K | K | %93 | Doğru | Otomatik kabul |
| 2 | L | K | %84 | Yanlış | Otomatik kabul |
| 3 | O | O | %92 | Doğru | Otomatik kabul |
| 4 | K | L | %55 | Yanlış | İnsan kontrolü |
| 5 | L | L | %95 | Doğru | Otomatik kabul |
| 6 | O | K | %52 | Yanlış | İnsan kontrolü |

## Accuracy (doğruluk)
Accuracy = Doğru tahmin / Toplam tahmin = 3 / 6 = **%50**

## Precision (hedef sınıf: K)
K olarak tahmin edilenler: Örnek 1, 2 ve 6
- TP (gerçekten K): 1 (Örnek 1)
- FP (K sanılan ama K olmayan): 2 (Örnek 2 ve 6)

Precision = TP / (TP + FP) = 1 / 3 = **%33,3**

## İnsan kontrolü
Güven skoru %80'in altında olan **Örnek 4 ve 6** insan kontrolüne gönderilir.

## Yüksek güvenli yanlış tahmin
**Örnek 2:** Gerçek sınıf L iken model %84 güvenle K demiştir. %80 eşiğini geçtiği için bu hata otomatik kabul edilir.

## Yüksek güven neden doğruluk garantisi değil?
Güven skoru, modelin kendi tahminine ne kadar olasılık verdiğini gösterir; tahminin doğruluğunu kanıtlamaz. Benzer görünen tabelalar, kötü ışık, bulanık fotoğraf veya eksik eğitim verisi yüzünden model yanlış cevaptan da emin olabilir.
