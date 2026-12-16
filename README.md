<h1 align="center">📅 Çalışma Planı ve Hedef Takip Sistemi</h1>

<p align="center"><b>Öğrencinin hedeflerini görevlere bölüp planladığı ve çalıştığı süreyi takip ettiği masaüstü uygulaması.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-25-ED8B00?style=flat&logo=openjdk&logoColor=white" alt="Java 25">
  <img src="https://img.shields.io/badge/arayüz-JavaFX-3776AB?style=flat" alt="JavaFX">
  <img src="https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white" alt="Maven">
  <img src="https://img.shields.io/badge/birim%20test-184-43A047?style=flat" alt="184 birim testi">
</p>

> Bu depo proje vitrinidir. Veri Yapıları dersi için 4 kişilik ekiple geliştirdik; kaynak kod ekibin özel deposunda.

## Benim yaptığım kısım: arayüz

- Giriş, kayıt, profil ve görev ekleme ekranları (JavaFX ve FXML)
- Görev düzenleme ve silme akışı
- Bütün ekranların kullandığı ortak renk teması (koyu ve mavi palet)

## Özellikler

- 🎯 Hedef oluşturma, hedefi öncelikli ve saatli görevlere bölme
- 🗓️ Günlük ve haftalık çalışma planı
- 🔥 En acil görevi öne çıkarma, geciken görevleri gösterme
- ⏱️ Çalışma süresi kaydı, ilerleme yüzdesi ve günlük seri
- ↩️ Görevlerde yapılan son işlemi geri alma
- 🔐 Düz metin yerine hash olarak saklanan şifre, kurtarma koduyla sıfırlama

## Kendi yazdığımız veri yapıları

Java'nın hazır koleksiyonları yerine ekipçe yazdığımız yapılar kullanılıyor:

| Veri yapısı | Nerede kullanılıyor? |
|---|---|
| Hash tablosu | Kullanıcıyı adıyla hızlı bulmak, çalışılan günleri tutmak |
| Bağlı liste | Hedefleri ve görevleri sırayla saklamak |
| Yığın | Geri alma: son yapılan işlem ilk geri alınır |
| Öncelik kuyruğu | En acil görevi en önce vermek |
| İkili arama ağacı | Görevleri tarihe göre sıralı tutmak, tarih aralığı sorgulamak |
| Kuyruk | Günlük ve haftalık planı sırayla sunmak |

## Yapı

Ekranlar, iş mantığı ve dosya işlemleri ayrı katmanlarda. Kurallar servislerde denetlenir, ekranlar yalnızca sonucu gösterir.

---

[Alaaddin Aksoy](https://github.com/alaaddin61)
