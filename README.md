# Arda Yakın — Seçilmiş projeler

Bilgi Güvenliği Teknolojisi öğrencisi · Bandırma Onyedi Eylül Üniversitesi, Gönen MYO.

[Portföy](https://ardayakn.github.io) · [PDF CV](https://ardayakn.github.io/Arda_Yakin_CV.pdf) · [İletişim](mailto:ardayakn17@gmail.com)

Ticari projelerin kaynakları özel depoda tutulur. Bu depo ürün tanıtımı ve güvenli ekran görüntülerini içerir.

## CafeOS — POS

![CafeOS — POS](cafeos.png)

Ayrı yerel kopyada eksik giriş ve CSS yapılandırması tamamlandı. Lisans doğrulaması ve masaya örnek sipariş ekleme çalıştı. Görsel sentetik veriden; orijinal sisteme yazılmadı. Nginx işlemleri yerel kopyada devre dışı.

## Emir Motor ERP ve katalog

![Emir Motor ERP ve katalog](emirmotor.png)

Stok, satış, servis ve şube finans süreçleri; iç müşteri/maliyet alanlarını taşımayan halka açık araç kataloğu. React, TypeScript, Express ve PostgreSQL.

[Ürün sitesi](https://emirmotor.com)

## Cafegram / CafeOS

![Cafegram / CafeOS](cafegram.png)

QR menü, masa koduyla sipariş, sunucuda fiyat hesaplama ve işletme izolasyonu. CafeOS ayrı POS bileşeninde garson, adisyon, tahsilat ve rapor ekranlarını kapsar. CafeOS canlı giriş ekranı bu kontrolde boş gövde verdi; tam canlı POS testi yapılmış sayılmaz.

[Ürün sitesi](https://cafegram.com.tr)

## Damgala

![Damgala](damgala.png)

İşletme/çalışan rolleri, kişisel QR kartı, damga ve ödül yönetimi. Görsel, sentetik veriyle çalışan ayrı yerel kopyadan. Henüz yayında değil; gerçek Wallet sağlayıcı/cihaz onayı tamamlanmadı.

## ACTDIVE

![ACTDIVE](actdive.png)

Kurumsal ürün/hizmet vitrini. Ayrı Auth projesinde yetkilendirme kodu, PKCE ve oturum iptali akışları.

[Ürün sitesi](https://actdive.com)

## Terzioğlu Turizm

![Terzioğlu Turizm](terzioglu.png)

Tur içerikleri, rezervasyon ve yönetim paneli içeren web uygulaması.

[Ürün sitesi](https://terziogluturizm.com)

## BİSEV

![BİSEV](bisev.png)

Duyuru, etkinlik, galeri ve kurum içerikleri için yönetim panelli web uygulaması.

[Ürün sitesi](https://bisev.com.tr)

## Diğer çalışmalar

- **Clubwar:** kulüp bağlantılı sıralama ve ödeme akışları. Alan adına bağlı değil.
- **WatchJoin:** senkron video izleme çalışması; [RblSb/SyncTube](https://github.com/RblSb/SyncTube) MIT altyapısını kullanır. Temel altyapı için özgün yazarlık iddiası yoktur.

## Açık kaynak güvenlik projeleri

| Proje | Problem / çözüm | Doğrulama |
|---|---|---|
| [POS Security Lab](https://github.com/ardayakn/pos-security-lab) | Yetki, işletme izolasyonu ve eşzamanlı iade sınırı | 14 test |
| [Incident Triage](https://github.com/ardayakn/incident-triage) | SSH/uygulama olayları, dört ilişkilendirme kuralı | 7 test |
| [Network Policy Audit](https://github.com/ardayakn/network-policy-audit) | CIDR erişim politikası ve gerçek TCP ölçümü | 5 test |
| [Release Security Gate](https://github.com/ardayakn/release-security-gate) | Trivy raporları, süreli istisnalar ve SBOM | 5 test |
| [Evidence Timeline](https://github.com/ardayakn/evidence-timeline) | SHA-256 manifesti ve değişiklik doğrulaması | 5 test |

Toplam 36 yerel test geçti. Her güvenlik deposunda kurulum, kullanım, sınırlar, test kodu ve gerçek arayüz ekranı bulunur.
