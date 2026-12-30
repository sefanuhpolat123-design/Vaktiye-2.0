# Gereksinimler

## Kimlik
- Paket: com.vaktiye.app · Ad: Vaktiye · minSdk 26 · compile/targetSdk 36
- Dil: yalnızca Türkçe, tüm metinler strings.xml içinde
- Lisans yok · analitik yok · widget yok · 4 sekme (Ana, Alarmlar, Konumlar, Ayarlar)

## Vakit kaynağı
- Modlar: Otomatik / Diyanet / Ezanvakti / Hesaplayıcı. İlk açılışta sorulur, ayarlardan değiştirilir.
- Otomatik sıra: Diyanet → Ezanvakti → önbellek → hesaplayıcı. Önbellek tazelik sınırı 60 dk.
- Alarmlar her zaman hesaplayıcıdan; ağ yoksa da çalışır.
- Hesaplayıcı Diyanet ile birebir eşleşir; rejim sabitleri yıla göre seçilir.

## Doğruluk ölçümü
- Her ayın 1'i 04:00, koşulsuz. Kullanıcının en fazla 20 kayıtlı konumu.
- Tam dakika eşitliği; gün içinde 3 vakit üst üste uyuşmazsa bildirim + rapor.
- Ağ yoksa 3 gün, günde bir kez tekrar. Son 12 rapor saklanır. CSV + JSON dışa aktarma.

## Konum
- İl/ilçe seçimi + GPS + haritadan seçim (osmdroid, OSM döşeme, kendi user-agent).
- 1.003 ilçe, 81 il. Çözümleme ad-tabanlı, `copied_from` ilçeler il merkezini kullanır.

## Alarm
- USE_EXACT_ALARM. Tam ekran varsayılan kapalı.
- 5 ezan + 1 sela sesi `res/raw`, kırpma, önizleme, ses seviyesi, erteleme, tekrar maskeleri.

## Takvim
- Ana ekranda kart → tam ekran. 30 gün, 365 gün, Ramazan imsakiyesi. Altı vakit.
- PNG + PDF dışa aktarma, alt bilgide logo + uygulama adı.

## Kalite
- Her ekran kendi ViewModel + UiState. ServiceLocator ile elle DI.
- Room, destructive fallback yok, şema testi zorunlu.
- CI: lint, birim testleri, debug APK, imzalı release APK artifact.
- Yerel çökme kaydı son 7 gün, ayarlardan paylaşılır.
