# Death Valley Radar V6 — Hazır Kurulum Paketi

Bu paket, gönderdiğiniz ikinci görseldeki yoğun radar/dashboard düzenini temel alan **kuruluma hazır statik sürümdür**.

## İçerik
- `index.html` — tam arayüz, katmanlar, harita, 7 Ancient sayaçları, filtreler ve drop havuzu.
- `death-valley-map.png` — Death Valley haritası.
- `design-reference.png` — ikinci görselin tasarım referansı.

## En kolay kurulum — GitHub Pages
1. ZIP'i açın.
2. Dosyaların tamamını GitHub repository'nizin ana dizinine yükleyin.
3. Commit yapın.
4. **Settings → Pages → Deploy from branch → main / root** seçin.
5. Sayfayı açın.

## Sayaç davranışı
- Haritadaki Ancient noktasına veya sol listedeki Ancient adına tıklamak **sayacı yeniden başlatmaz**.
- Sayaç sadece `TOPLANDI · BAŞLAT` butonuyla başlar.
- Her Ancient'in kendi bitiş zaman damgası vardır.
- Sayfa yenilense bile kalan süre `localStorage` üzerinden devam eder.
- Tarayıcı uykuya geçse bile geri dönüşte süre `Date.now()` ile yeniden hesaplanır; interval drift'i kullanılmaz.
- `RESET` sadece seçilen Ancient'in sayacını READY yapar.

## Önemli veri notu
Harita üzerindeki spawn bölgeleri ve drop havuzları arayüzde araştırma/eşleştirme verisi olarak sunulmuştur. Oyun içi X/Y koordinatları veya drop oranları doğrulanmadan kesin oyun verisi kabul edilmemelidir. Sayaç süreleri V6 yapılandırmasındaki değerlerdir ve panelden değiştirilebilir.

## Drop verisi güncellemesi

Ancient drop havuzları, Rise Online World forumundaki Ancient Gatherings duyurusu ile eşleştirilmiştir. Arayüzdeki değerler yüzde drop oranı değildir; resmi açıklamadaki materyal havuzunda bulunan adetlerdir. Kaynak: https://forum.riseonlineworld.com/mobile/konular/rise-online-world-mobile-ancient-gatherings.44/

Güncel havuzlar: Ancient Tree, Ancient Mine, Ancient Stone, Ancient Excavation Site, Ancient Beast, Ancient Basket ve Ancient Bush. Sayaç süreleri de aynı duyurudaki respawn süreleriyle eşleştirilmiştir.
