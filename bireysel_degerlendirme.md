# Görev 4: Bireysel Değerlendirme

**1. Tabela tanıma için hangi makine öğrenmesi türü kullanılabilir?**
Denetimli öğrenme (sınıflandırma). Model, hangi yeri gösterdiği etiketlenmiş tabela fotoğraflarıyla eğitilir.

**2. CNN ve aktarımlı öğrenme nasıl kullanılabilir?**
CNN görüntüdeki kenar, şekil ve yazı gibi özellikleri öğrenir. Aktarımlı öğrenmede büyük veriyle önceden eğitilmiş bir CNN alınır, son katmanları kampüs tabelalarıyla yeniden eğitilir. Böylece daha az veriyle iyi sonuç alınabilir.

**3. ELIZA ile büyük dil modelleri arasındaki temel fark nedir?**
1966'daki ELIZA, önceden yazılmış kurallar ve kalıp eşleştirmeyle cevap verirdi. Büyük dil modelleri ise çok büyük metin verisinden öğrendikleri örüntülerle yeni cevaplar üretir ve bağlamı çok daha iyi takip eder.

**4. Hangi durumlarda kural tabanlı sistem tercih edilebilir?**
Kapalı bağlantı, eksik hedef, acil durum yönlendirmesi gibi cevabın her zaman aynı ve öngörülebilir olması gereken durumlarda.

**5. Yanlış yönlendirme nasıl önlenebilir?**
Yalnızca güncel harita verisi kullanılmalı, rota bağlantı listesine göre kontrol edilmeli, hedef belirsizse soru sorulmalı ve haritada olmayan yer uydurulmamalıdır.

**6. Kişisel veriler nasıl korunur?**
Gereksiz veri toplanmamalı, tabela fotoğraflarındaki yüzler bulanıklaştırılmalı, kayıtlar şifrelenip süresi dolunca silinmeli ve kullanıcıdan açık rıza alınmalıdır.

**7. Deneylerde karşılaşılan en önemli hata nedir?**
Basit promptta, hedef belli olmadığı halde yapay zekânın Danışma'ya rota vermesi.

**8. Ne zaman insan kontrolü gerekir?**
Güven skoru %80'in altındaysa, harita bilgisi ile tabela tahmini çelişiyorsa, acil veya erişilebilirlikle ilgili durumlarda. Örnek 2'deki gibi yüksek güvenli hatalar olabileceği için otomatik kabul edilenlerden de ara sıra örnek kontrol edilmelidir.
