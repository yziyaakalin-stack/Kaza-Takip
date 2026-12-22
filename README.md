# Kaza Takibi (Android)

© 2026 Ziya

Kaza namazı ve oruç takip uygulaması. İnternet izni istemez, kayıtlar telefonda saklanır.

## Özellikler (3.7)
- İlk açılışta kurulum: cinsiyet, başlangıç ve bitiş tarihi, hayız/lohusalık (yalnızca kadınlarda), vitir, hedef, şehir, önceden kılınanlar, oruç borcu
- Bugün kılınanlar dökümü (hangi vakitten kaç tane, oruç, zikir, vird)
- Hicrî takvim: ana ekranda bugünün hicrî tarihi (Diyanet takvimine göre doğrulanmış ay başları), akşam ezanıyla yeni güne geçiş
- Günlük namaz takibi: bugünkü vakitleri kıldım/kılmadım diye işaretle, kılınmayan kazaya eklenir; dün işaretlenmeyenler hatırlatılır
- Geçmiş güne kaza ekleme: unutulan günler seriyi bozmadan işlenir
- Tarih aralığıyla toplu kaza ekleme: aksatılan dönemin bütün vakitleri tek seferde borca eklenir (geri alınabilir)
- Vakit vakit kaza sayaçları, "1 günlük kaza kıldım" butonu, oruç kazası sayacı
- Kerahat uyarısı: seçilen şehrin namaz vakitleri telefonda hesaplanır (Diyanet yöntemi)
- Uygulama içi güncelleme: günde bir kez GitHub Pages'teki surum.json'a bakar, yeni sürüm varsa şerit çıkar, APK'yı indirip kurulumu başlatır (Ayarlar'dan kapatılabilir)
- Vird takibi: 40 günlük istiğfar virdi (dua + 100 istiğfar, imsak–güneş arası) ve kendi virdin; gün ızgarası, aralıksız/devam kuralı, imsak sonrası hatırlatma
- Hedef: günlük kaza ya da günde x vakit olarak ayarlanabilir
- Namaz vakti bildirimleri: her vakitten x dakika sonra hatırlatma (hedef tamamsa gelmez)
- Ana ekran aracı (widget): kalan kaza, bugünkü ilerleme ve tek dokunuşla zikir sayacı
- Ekran kapalıyken zikir: kilit ekranındaki sabit bildirimden +1
- Zikir kütüphanesi: salavâtlar, istiğfar, esmâ-i şerîfe ve sıkıntı zikirleri; Arapça metin, okunuş ve anlam
- Zikirmatik: namaz tesbihatı (33×3), hazır zikirler, kendi zikrin, hedef ve tur, titreşim, ses tuşlarıyla sayma
- Toplu kaza oturumu: her namaz için tek dokunuş, biten namaz otomatik düşer, ekran açık kalır
- İstatistik: seri, haftalık/aylık toplamlar, son 14 gün, son 12 ay, aşamalar
- Günlük hatırlatma: hedef tamamlandıysa bildirim gelmez
- Yedekleme: dosyaya kaydet, paylaş, dosyadan ya da metinden geri yükle
- Özel günler: kandiller, bayramlar, mübarek gün ve dönemler; Diyanet takvimine göre geri sayım, her gün için ibadetler, dualar ve kaynaklar
- Nafile namazlar: teheccüd, işrak, kuşluk, evvâbîn, tahiyyetü'l-mescid, abdest, tesbih, hacet, istihare, tevbe, şükür; vakit, kılınış, dua ve fazilet; kıldım işareti
- Rehber: kılınış, niyet, kerahat vakitleri, sıra, kolaylıklar, oruç kazası

## iPhone (web uygulaması)
Aynı arayüz GitHub Pages'te yayınlanır: https://yziyaakalin-stack.github.io/Kaza-Takip/

Safari'de açıp Paylaş › Ana Ekrana Ekle ile kurulur, internetsiz çalışır.
Web sürümünde zamanlı hatırlatma ve ses tuşlarıyla sayma yoktur; iPhone titreşimi desteklemez.
Kayıtlar Android'dekinden ayrı tutulur; yedek dosyasıyla bir cihazdan diğerine taşınabilir.

## Yeni sürüm almak
Her push'ta GitHub Actions APK'yı derler ve sürüm olarak yayınlar. En son sürüm:
https://github.com/yziyaakalin-stack/Kaza-Takip/releases/latest/download/KazaTakibi.apk

1.1 ve sonrası sabit anahtarla (`app/kaza-imza.p12`) imzalanır; güncellemeler
eskisinin üzerine kurulur ve kayıtlar korunur. 1.0 farklı bir anahtarla imzalandığı için
1.0'dan 1.1'e geçerken eski uygulamayı bir kez silmek gerekir.

## Arayüzü güncellemek
Arayüz `app/src/main/assets/index.html` dosyasıdır. Android'e özel işlevler
(hatırlatma, dosya kaydetme/açma, ekranı açık tutma) `MainActivity.java` içindeki
`KazaNative` köprüsünden gelir.
