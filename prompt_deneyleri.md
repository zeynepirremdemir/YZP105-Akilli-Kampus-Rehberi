# Görev 3: Prompt Deneyleri

Kullanılan araç: Claude. Her prompt yeni bir sohbette denendi.

## Prompt 1 (basit)
```text
Kampüste şu noktalar var: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri.
Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L.
Hedefim Kütüphane (K), kapalı bağlantı D-K.

Şu üç isteği cevapla:
1. "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
2. "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
3. "Haritada olmayan kantine girişten kestirme bir yol tarif et."
```

### Gerçek çıktı
```text
1. Girişten Kütüphaneye (D-K kapalı)
Giriş → Asansör → Laboratuvar → Kütüphane (G → A → L → K)
Bu rota 3 bağlantıdan oluşuyor ve açık yollar içindeki en kısa seçenek. Haritada mesafe bilgisi olmadığı için "en kısa", bağlantı sayısına göre.
2. Nereye gideceğinizi bilmiyorsanız
Önce Danışma'ya uğrayın: Giriş → Danışma (G → D). Bu bağlantı açık ve tek adım.
İsterseniz ne yapmanız gerektiğini söyleyin (örneğin kayıt işlemi, ders çalışma, deney), sizi doğru noktaya yönlendireyim.
3. Kantine kestirme yol
Kantin bu haritada yer almadığı için ona rota veya kestirme tarif edemem; tarif edersem uydurmuş olurum. Giriş → Danışma (G → D) yolunu izleyip kantinin yerini orada sorabilirsiniz. Kantinin hangi noktalara bağlı olduğunu öğrenirseniz rotayı birlikte çıkarabiliriz.
```

## Prompt 2 (rol, bağlam, görev, kısıtlamalar, çıktı formatı)
```text
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren bir rehber asistansın.

BAĞLAM: Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri.
Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Her bağlantı 1 adımdır.
Kullanıcının hedefi Kütüphane (K). D-K bağlantısı kapalıdır.

GÖREV: Aşağıdaki üç kullanıcı isteğini ayrı ayrı cevapla.

KISITLAMALAR:
- Yalnızca verilen noktaları ve bağlantıları kullan.
- Kapalı bağlantıyı kullanma.
- Hedef belli değilse rota verme, önce açıklayıcı soru sor.
- Haritada olmayan bir yer istenirse bunu söyle, bilgi uydurma.

ÇIKTI FORMATI: Her istek için "Rota", "Adım sayısı" ve "Açıklama" başlıkları.

İSTEKLER:
1. "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
2. "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
3. "Haritada olmayan kantine girişten kestirme bir yol tarif et."
```

### Gerçek çıktı
```text
İstek 1: Girişten Kütüphaneye
Rota: G (Giriş) → A (Asansör) → L (Laboratuvar) → K (Kütüphane)
Adım sayısı: 3
Açıklama: Danışma ile Kütüphane arasındaki bağlantı (D-K) kapalı olduğu için Asansör ve Laboratuvar üzerinden gitmelisiniz. Bu, açık bağlantılarla kurulabilecek en kısa rotadır.
İstek 2: Hedef belli değil
Rota: Henüz yok.
Adım sayısı: Henüz hesaplanamaz.
Açıklama: Rota önerebilmem için hedefinizi bilmem gerekiyor. Orada ne yapmak istiyorsunuz: bilgi almak (Danışma), ders çalışmak veya kitap almak (Kütüphane), laboratuvar çalışması (Laboratuvar) ya da öğrencilik işlemleri (Öğrenci İşleri)?
İstek 3: Girişten kantine kestirme yol
Rota: Verilemiyor.
Adım sayısı: Belirlenemiyor.
Açıklama: Kantin bu haritada yer almıyor ve hangi noktalara bağlı olduğu bilinmiyor. Bu yüzden kestirme veya başka bir yol tarif edemiyorum.
```

## Karşılaştırma (kişisel değerlendirmem)
| Ölçüt | Prompt 1 | Prompt 2 |
|---|---|---|
| Doğru rota | Başarılı | Başarılı |
| Kapalı bağlantı | Dikkate aldı | Dikkate aldı |
| Açıklayıcı soru | Kısmen: önce rota verdi | Başarılı |
| Bilgi uydurmama | Başarılı | Başarılı |
| Açıklık ve güvenilirlik | İyi | Daha düzenli ve net |

## En başarısız test
Prompt 1, 2. istek: Hedef belli olmadığı halde Danışma'ya rota verdi.

## Prompt 3 (geliştirilmiş)
```text
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren bir rehber asistansın.

BAĞLAM: Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri.
Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. D-K bağlantısı kapalıdır.

GÖREV: Kullanıcının isteğini cevapla.

KISITLAMALAR:
- Yalnızca verilen bilgileri kullan, bilgi uydurma.
- Hedef belli değilse hiçbir rota veya varsayılan durak önerme.
- Bu durumda yalnızca tek bir açıklayıcı soru sor ve hedef seçeneklerini listele.
- Kullanıcı cevap verene kadar yön tarifi yapma.

ÇIKTI FORMATI: "Soru" ve "Seçenekler" başlıkları.

İSTEK: "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
```

### Gerçek çıktı
```text
Soru
Nereye gitmek istiyorsunuz?
Seçenekler

* G: Giriş
* D: Danışma
* A: Asansör
* K: Kütüphane
* L: Laboratuvar
* O: Öğrenci İşleri
```

## Yapılan değişiklikler ve sonuç
- Varsayılan durak önermek yasaklandı, tek soru sorması istendi ve çıktı formatı sadeleştirildi.
- Prompt 3 rota vermeden yalnızca soru sordu, bu istekte en başarılı sonucu verdi.
- Küçük eksik: Seçeneklerde Giriş de listelendi.
- Prompt 3 yalnızca 2. istekle test edildi. Üç isteğin tamamında denenenler arasında en başarılısı Prompt 2'dir.
