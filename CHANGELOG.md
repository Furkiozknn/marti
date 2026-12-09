# Değişiklik günlüğü

## v2.3 · Aralık 2026

Karşılaştırma turu. Denge, puanlama ve rota üretimi değişmedi; her şey görüntü/ses/kayıt katmanında ekleme olarak geldi.

### Yenilikler
- **Düşük enerji uyarısı:** Enerji %25'in altına inince yumuşak çift vuruşlu bir ses (Efekt kaydırıcısına bağlı) ve hafif titreşim (Titreşim anahtarına ve "hareketi azalt"a uyar) gelir; %12'nin altında sıklaşır.
- **Koşu içi hedef:** Üst bildirim şeridinde günlük görevlerden tamamlanmaya en yakın olanın ilerlemesi ("Hedef · Kombo 7/10") görünür; tamamlanınca satır sıradaki göreve geçer.
- **Başarım ilerlemesi:** Yenilikler penceresinde kilitli başarımların altında gerçek sayaçlardan ilerleme (Bir kilometre, Boğaz'ı geçtin, Simit sofrası, Kombo ustası, Üç bin); koşu bitiş kartında en yakın başarım tek satırda. `arena.marti.stats` içine `bestSimit` alanı eklendi (eski kayıt uyumlu, en iyi skor kaydından doldurulur).
- Yeni metinler TR ve EN; sürüm etiketi "v2.3 · Aralık 2026".

## v2.2 · Aralık 2026

Oynanış turu. Mevcut modların dengesi, puanlaması ve bulmaca/rota üretimi değişmedi; yeni özellikler ekleme olarak geldi.

### Yenilikler
- **İstatistikler:** Yenilikler penceresinde toplam koşu, simit, balık, mesafe, uçuş süresi, en iyi kombo, en büyük sürü ve en uzun mesafe. Yeni kayıt anahtarı `arena.marti.stats`; sayaçlar bu sürümden itibaren işler, en uzun mesafe mevcut top-5 kaydından doldurulur. `?auto` botu yazmaz; ödüllü devamda ilk bitiş geri alınır, devam eden koşu bir kez sayılır.
- **Mesafe rekoru:** Kayıtlı en uzun mesafen 300 m veya üstündeyse onu geçtiğin an bildirim, ses ve küçük bir efekt gelir (azaltılmış harekette yalnızca bildirim ve ses). Koşu bitiş kartında "Rekora N puan kaldı" ve mesafe rekorun görünür.
- **Hızlı yeniden başlama:** `R` tuşu koşu sırasında, duraklatmada ve koşu bitiş kartında koşuyu hemen yeniden başlatır (günlük koşu aynı günlük olarak yeniden başlar).
- **Görev ilerleme çubuğu:** Ana menüdeki günlük görev satırlarının arkasında ilerleme çubuğu dolar (yüksek kontrastta daha belirgin).
- Yeni metinler TR ve EN eklendi; sürüm etiketi "v2.2 · Aralık 2026".

## v2.1.1 · Aralık 2026

Kararlılık güncellemesi. Oynanış, denge ve kayıt anahtarları değişmedi.

### Düzeltmeler
- **Dalış düğmesi:** Düğmeyi basılı tutup bırakınca martı fazladan 0,7 sn daha dalıyordu; artık yalnızca kısa dokunuş bu ek dalışı verir.
- **Yükleme sayacı:** Sayaç, 3 sprite dosyasını da sayar; "9/9" görünüp düğmenin kilitli kalması giderildi.
- **Yükleme hatası:** 10. ve 20. saniyede üst üste iki uyarı kutusu açılmıyor, tek kutu gösteriliyor.
- **Kayıt yalıtımı:** `?auto` / `?nosave` / `?demo` açılışları yerel kayda hiçbir şey yazmaz.
- **Bozuk kayıt:** Hasarlı `localStorage` değerleri menüde güvenli sayıya çevrilir.
- Portal sürümlerinde koşu sonu kartındaki "Başka oyun" düğmesi gizlenir.

### Cila
- Erişilebilirlik (♿) düğmesi 44 px dokunma hedefi oldu.
- Fare ve klavye kullanan cihazlarda ekrandaki dalış düğmesi gizlenir (Boşluk ya da fare basılı tutma çalışır); dokunmatik cihazlarda görünür.
- Görev kaydı en çok saniyede bir yazılır (oyun içi gereksiz depolama yazımı azaldı).

## v2.1 · Kasım 2026

Bakım ve yenilik güncellemesi. Oyunun adresi, kayıt verisi (`arena.marti.*`) ve oynanış değişmedi; eski kayıtlarla açılır.

### Yenilikler
- **Başarımlar:** 11 yerel rozet (ilk uçuş, 1 km, 3 km, simit sofrası, balıkçı martı, kombo ustası, kıl payı, gece martısı, yavru büyüdü, günün üç görevi, üç bin puan). Koşu bitiş kartında ve Yenilikler penceresinde görünür; kayıt `arena.marti.save` içindeki `ach` alanında tutulur. `?auto` botu yazmaz.
- **Rekor bildirimi:** Kendi en iyi skorunu koşu sırasında geçtiğin an ses, titreşim ve küçük bir kutlama efektiyle haber verilir (azaltılmış hareket açıksa efekt yok).
- **Sürüm etiketi ve Yenilikler penceresi:** Ana menünün altında "v2.1 · Kasım 2026", ayarlarda sürüm satırı, Esc ile kapanan Yenilikler penceresi.
- **Diğer oyunlar bağlantısı:** Ana menüden https://furkiozknn.github.io/ adresine (portal sürümlerinde gizli).

### Düzeltmeler ve sayfa
- Ana menü alt bağlantıları ve "Günün Meydan Okuması" düğmesi 44 px dokunma hedefinin altındaydı; büyütüldü.
- Paylaşım meta verisi tamamlandı: `twitter:title`, `twitter:description`, `twitter:image`, `theme-color`.
- `404.html` eklendi (oyuna ve merkez sayfaya dönüş bağlantılı).
- README güncellendi, `test/duman.mjs` duman testi eklendi.
