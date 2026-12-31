# Görev 1: Rota ve Kurallar

**Grup:** Çift | **Hedef:** Kütüphane (K) | **Kapalı bağlantı:** D – K

## En kısa rotalar
| Durum | Rota | Adım |
|---|---|---|
| Tüm bağlantılar açık | G → D → K | 2 |
| D – K kapalı | G → A → L → K | 3 |

## BFS ve DFS karşılaştırması
- **BFS (genişlik öncelikli):** Önce 1 adımlık, sonra 2 adımlık noktaları gezer. Tüm bağlantıların maliyeti eşit olduğu için hedefi ilk bulduğu yol en kısa yoldur.
- **DFS (derinlik öncelikli):** Bir yolu sonuna kadar izler, tıkanınca geri döner. Bir yol bulur ama en kısa olacağını garanti etmez. Örneğin G → D → O → A → L → K (5 adım) yolunu bulabilir.

**Sonuç:** Her bağlantı 1 adım olduğu ve en kısa rota arandığı için **BFS daha uygundur.**

## IF–THEN kuralları
1. **IF** D – K bağlantısı kapalıysa **THEN** bu bağlantıyı haritadan çıkar ve en kısa yolu yeniden hesapla.
2. **IF** kullanıcı hedef belirtmediyse **THEN** rota oluşturma, "Nereye gitmek istiyorsunuz?" diye sor.

## Kuralların senaryomda çalışması
- D – K kapalı olduğunda sistem G → D → K yerine G → A → L → K rotasını (3 adım) önerir.
- Kullanıcı "Bir yere gitmem gerekiyor" derse sistem tahmin yürütmez, haritadaki noktaları sayıp hedefi sorar.
