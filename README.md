# Kurumsal Mimari İnceleme Formu

Bir kurumun, **ilk alım** sürecinde tedarikçi firmalara gönderdiği tek dosyalık (offline) bir mimari inceleme formudur. Firma; katman katman soruları yanıtlar, mimari topolojiyi çizer, bileşen spesifikasyonlarını girer ve sonucu PDF olarak dışa aktarıp e‑posta ile iletir.

## Özellikler

- **Tek dosya, sıfır bağımlılık:** Tüm uygulama [index.html](index.html) içinde (HTML + CSS + Vanilla JS). Sunucu, build veya internet gerektirmez.
- **Offline / e‑posta ile taşınabilir:** `file://` üzerinden çift tıkla açılır. Veriler yalnızca tarayıcıda (`localStorage`) tutulur, hiçbir yere gönderilmez.
- **Katmanlı soru seti:** Genel, Uygulama, Ağ, Güvenlik, Veritabanı, Sunucu, İzleme, Performans katmanları.
- **Farklı soru tipleri:** Evet/Hayır/N‑A, tekli seçim, çoklu seçim, metin, sayı ve **koşullu** (bir önceki cevaba bağlı) sorular.
- **Topoloji çizimi:** Sürükle‑bırak bileşenler, bağlantılar, DMZ / İç Ağ gibi bölgeler (zone) ve geniş bir **Kubernetes Cluster** objesi.
- **Bileşen spesifikasyonları:** Her bileşene tıklanınca türüne özel spesifikasyon penceresi açılır (ör. uygulama için teknoloji/replika, veritabanı için sürüm/HA, cluster için master/worker).
- **Doğrulama kapısı:** Bileşenlerin spesifikasyonu doldurulmadan bir sonraki adıma geçilemez; eksik bileşenler çizimde **kırmızı** ve `!` ile işaretlenir.
- **Varsayılan şablon:** Sayfa ilk açıldığında DMZ + İç Ağ + Kubernetes Cluster içeren başlangıç topolojisi otomatik çizilir.
- **Özet & PDF:** Yanıtların ve topolojinin özeti tek sayfada; tarayıcının "Yazdır → PDF olarak kaydet" özelliğiyle çıktı alınır.

## Kullanım

1. [index.html](index.html) dosyasını bir tarayıcıda açın (çift tıklayın).
2. **Başlangıç** ekranında firma ve proje bilgilerini girin.
3. Katmanlardaki soruları yanıtlayın.
4. **Topoloji** ekranında bileşenleri yerleştirin, bağlayın ve her birine tıklayıp spesifikasyonlarını girin.
5. **Sunucu Kaynak** ekranında platform ve kaynak gruplarını tamamlayın.
6. **Özet & PDF** ekranından çıktı alıp e‑posta ile iletin.

Veriler otomatik olarak tarayıcıda saklanır; **Kaydet** ile de manuel kaydedebilir, **Yeni Form** ile sıfırlayabilirsiniz.


## Teknik notlar

- `localStorage` anahtarı: `mimari_inceleme_form_v1`.
- Tüm arayüz Türkçedir ve harici font/kütüphane kullanmaz.
- Topoloji SVG tabanlıdır; bölgeler (zone) ve bileşenler (node) ayrı yönetilir. Kubernetes Cluster, içine iş yükü (app, auth, ingress, job vb.) yerleştirilebilen geniş bir bölge objesidir.
