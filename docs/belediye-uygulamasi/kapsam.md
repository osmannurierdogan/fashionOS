# Belediye Yönetim Uygulaması: Kapsam ve Karar Dokümanı

Sürüm: 0.1 (taslak) · Tarih: 26.12.2026 · Çalışma adı: **BelediyePlan**

Karar durumu etiketleri:

- **[İstek]**: Sizin açıkça belirttiğiniz gereksinim.
- **[Öneri]**: Benim önerdiğim karar. Onaylayana kadar değişebilir.
- **[Açık]**: Cevabınız gerekiyor. Bölüm 16'da toplandı.

---

## 1. Amaç

Belediyelerin **stratejik plan** ve **faaliyet raporu** hazırlayıp düzenlediği, birimlerden veri topladığı ve çıktı aldığı bir web uygulaması. Modüler kurulur; yeni modüller ihtiyaç oldukça eklenir. **[İstek]**

Çözdüğü sorun: Birimlerden Word ve Excel dosyalarıyla veri toplamak, bunları elle birleştirmek, sürümleri karıştırmak ve rakamların plan ile rapor arasında tutmaması.

## 2. Kapsam

### 2.1 İlk sürümde var

| Modül | İçerik |
|---|---|
| Kimlik ve kullanıcı yönetimi | Giriş, davet, şifre sıfırlama, roller |
| Kurum tanımları | Belediye bilgileri, birimler, dönemler |
| Stratejik plan | Hazırlama, düzenleme, onay, sürümleme |
| Faaliyet raporu | Birim veri girişi, birleştirme, onay, çıktı |
| Raporlama | İlerleme panosu, gerçekleşme tabloları, Word/PDF/Excel çıktısı |
| Denetim izi | Kim, neyi, ne zaman değiştirdi |

### 2.2 İlk sürümde yok **[Öneri]**

- Performans programının ayrı modülü (bkz. 2.3)
- Bütçe, muhasebe, taşınır/taşınmaz, personel/bordro
- Vatandaş portalı, talep ve şikayet yönetimi
- e-İmza, EBYS, e-Devlet ve dış sistem entegrasyonları
- Yerel mobil uygulama (web arayüzü tablet ve telefonda okunur olacak)
- Yapay zekâ ile metin yazımı

### 2.3 Performans programı hakkında **[Açık]**

Üç belge bir zincirdir: stratejik plan 5 yıllık hedefi koyar, performans programı yıllık hedef ve kaynağı belirler, faaliyet raporu gerçekleşeni anlatır. Faaliyet raporu "hedef / gerçekleşen" karşılaştırması için **yıllık hedef** değerine ihtiyaç duyar.

**[Öneri]** İlk sürümde her performans göstergesine yıllık hedef değerleri plan içinde girilir. Veri modeli performans programını (yıllık faaliyetler ve kaynak ihtiyacı) sonradan eklemeye uygun kurulur.

## 3. Mevzuat çerçevesi

Aşağıdakiler **doğrulanmadan** tasarım kuralı sayılmamalıdır. Resmî metinlere bu çalışma sırasında erişilemedi; bilgiler arama özetlerine ve genel bilgiye dayanır.

| Konu | Dayanak |
|---|---|
| Kamu mali yönetimi, stratejik plan, faaliyet raporu | 5018 sayılı Kanun |
| Belediyelerde stratejik plan (nüfusu 50.000 üstünde zorunlu) | 5393 sayılı Kanun md. 41 |
| Faaliyet raporunun Nisan meclis toplantısında sunulması | 5393 sayılı Kanun md. 56 |
| Büyükşehir belediyeleri | 5216 sayılı Kanun |
| Belgelerin şekil ve içerik kuralları | İlgili usul ve esas yönetmelikleri (Resmî Gazete 22.04.2021/31462 dahil; güncel hali kontrol edilmeli) |
| Kişisel veriler | 6698 sayılı KVKK |

Yapılacak iş: Mali hizmetler/strateji biriminden bir uzmanla zorunlu bölüm başlıkları, takvim ve onay akışı netleştirilir.

Kaynaklar (arama sonuçları): [2018 yönetmeliği, Resmî Gazete](https://resmigazete.gov.tr/eskiler/2018/02/20180226-10.htm) · [Sayıştay faaliyet raporları değerlendirme rehberi](https://www.sayistay.gov.tr/files/557_faaliyet%20raporlar%C4%B1%20degerlendirme%20rehberi_v2.pdf) · [Faaliyet raporları yönetmeliği, Lexpera](https://www.lexpera.com.tr/mevzuat/yonetmelikler/kamu-idarelerince-hazirlanacak-faaliyet-raporlari-hakkinda-yonetmelik)

## 4. Kullanıcı yapısı **[Öneri]**

### 4.1 Kurum yapısı

```
Platform
└── Belediye (kurum)
    ├── Başkanlık
    ├── Başkan Yardımcılığı
    └── Birim (Müdürlük / Daire Başkanlığı)
        └── Kullanıcılar
```

- Her kayıt bir `kurumId` taşır. İlk kurulum tek belediyeyle yapılır, ikinci belediye eklemek yeniden yazım gerektirmez. **[Açık]**
- Bir kullanıcı birden fazla birimde görevli olabilir.
- Kullanıcılar silinmez, pasifleştirilir. Geçmiş kayıtlar korunur.

### 4.2 Roller

| Rol | Kim | Ne yapar |
|---|---|---|
| Sistem yöneticisi | Uygulamayı işleten | Kurum açar, teknik ayarlar |
| Kurum yöneticisi | Bilgi işlem veya strateji sorumlusu | Kullanıcı, birim, rol, dönem tanımlar |
| Strateji koordinatörü | Strateji/Mali Hizmetler | Plan ve raporu yönetir, veri ister, birleştirir, geri gönderir |
| Birim yöneticisi | Müdür | Kendi biriminin verisini kontrol eder ve onaylar |
| Birim veri girişçisi | Personel | Kendi birimine ait verileri girer |
| Üst yönetici | Başkan, başkan yardımcısı | İzler, onaylar veya geri gönderir |
| Okuyucu | Denetçi, danışman | Yalnızca görüntüler |

## 5. Yetki yapısı **[Öneri]**

Yetki yapısı gereklidir: birimler birbirinin verisini değiştirmemeli, onaylanmış belge kilitlenmeli.

Yetki üç koşulun birleşimidir: **rol** (ne yapabilir) + **birim** (hangi veride) + **belge durumu** (ne zaman).

| İşlem | Sistem Y. | Kurum Y. | Koordinatör | Birim Y. | Veri G. | Üst Y. | Okuyucu |
|---|---|---|---|---|---|---|---|
| Kurum açma | ✔ | | | | | | |
| Kullanıcı ve birim yönetimi | ✔ | ✔ | | | | | |
| Plan yapısını düzenleme | | | ✔ | | | | |
| Gösterge gerçekleşmesi girme | | | ✔ | Kendi birimi | Kendi birimi | | |
| Birim onayı | | | | Kendi birimi | | | |
| Konsolide etme, geri gönderme | | | ✔ | | | ✔ | |
| Nihai onay ve yayınlama | | | | | | ✔ | |
| Görüntüleme | Teknik veri | Tümü | Tümü | Yayınlanan + kendi birimi | Yayınlanan + kendi birimi | Tümü | Yayınlanan |

- Rol ve yetkiler ilk sürümde sabittir. Özel rol tanımlama ekranı sonraya bırakılır.
- Her yetki kontrolü sunucuda yapılır. Arayüzde düğme gizlemek yeterli sayılmaz.

## 6. Giriş ve güvenlik

Kullanıcı girişi ve verilerin şifreli, güvenli tutulması zorunludur; hiçbir güvenlik adımı atlanmayacaktır. **[İstek]**

### 6.1 Hesap ve oturum **[Öneri]**

- Herkese açık kayıt yoktur. Kurum yöneticisi e-postayla davet eder, kullanıcı şifresini kendi belirler.
- Giriş: e-posta + şifre. Yönetici rollerinde iki aşamalı doğrulama (TOTP) zorunlu, diğerlerinde isteğe bağlı.
- Şifreler **Argon2id** ile özetlenir (hash). Düz metin ya da geri çözülebilir biçimde tutulmaz.
- Şifre en az 12 karakter; bilinen sızdırılmış şifreler reddedilir.
- Oturum: `HttpOnly`, `Secure`, `SameSite` çerez, sunucu tarafında iptal edilebilir oturum kaydı. Belirteç `localStorage` içinde tutulmaz.
- Boşta kalma süresi 30 dakika, azami oturum 12 saat.
- Hatalı girişlerde hız sınırı ve geçici kilit.
- Şifre sıfırlama bağlantısı tek kullanımlık ve kısa süreli.

### 6.2 Veri güvenliği **[Öneri]**

- Tüm trafik HTTPS (TLS).
- Veritabanı, yedekler ve dosya deposu diskte şifreli.
- TOTP sırrı gibi hassas alanlar ayrıca uygulama seviyesinde şifrelenir; anahtarlar kodda değil gizli anahtar kasasında tutulur.
- Girdi doğrulama, NoSQL enjeksiyonu, XSS ve CSRF koruması; yüklenen dosyalarda tür ve boyut denetimi.
- Denetim kaydı değiştirilemez; giriş denemeleri, yetki değişiklikleri, onaylar ve dışa aktarımlar kaydedilir.
- Günlük yedek, düzenli geri yükleme testi.
- KVKK: yalnızca gerekli kişisel veri toplanır, saklama süresi tanımlanır.

## 7. Stratejik plan modülü

### 7.1 Yapı

```
Stratejik Plan (ör. 2025–2029)
├── Metin bölümleri (sunuş, durum analizi, GZFT, paydaş analizi, misyon, vizyon, temel değerler ...)
└── Amaç
    └── Hedef
        ├── Sorumlu birim, işbirliği yapılacak birimler
        ├── Riskler, stratejiler, maliyet tahmini, tespitler, ihtiyaçlar
        └── Performans göstergesi
            └── Birim, yön, ağırlık, başlangıç değeri, 5 yıllık hedefler, izleme sıklığı
```

### 7.2 Özellikler **[Öneri]**

- Bölüm ağacı ve her bölüm için zengin metin editörü, tablo ve görsel ekleme
- Amaç, hedef ve göstergeler için yapılandırılmış formlar, otomatik numaralama (A1 → H1.1 → PG1.1.1)
- Hazır şablon; önceki plandan kopyalama
- Eksik alan denetimi (ör. sorumlu birimi veya yıllık hedefi olmayan gösterge)
- Bölüm bazlı yorum
- Onay akışı: **Taslak → İncelemede → Onaylandı → Yayınlandı**; geri gönderme gerekçeli
- Onaylanan plan kilitlenir. Değişiklik "güncelleme/revizyon" olarak yeni sürüm açar, eski sürüm saklanır

## 8. Faaliyet raporu modülü

### 8.1 Akış

1. Koordinatör yıl için raporu açar ve son tarih verir.
2. Sistem her birime yalnızca kendi göstergelerini ve metin bölümlerini getirir.
3. Veri girişçisi gerçekleşmeleri, açıklamaları ve faaliyetleri girer.
4. Birim yöneticisi onaylar veya düzeltme ister.
5. Koordinatör birim raporlarını konsolide eder; eksik olan geri gönderilir.
6. Üst yönetici onaylar.
7. Çıktı alınır, meclise sunulur ve yayınlanır. Meclis görüşmesi ilk sürümde sistem dışındadır; sonuç tarih ve not olarak kaydedilir.

### 8.2 İçerik **[Öneri]**

Genel bilgiler · amaç ve hedefler · faaliyetlere ilişkin bilgi ve değerlendirmeler (mali bilgiler, performans bilgileri) · kurumsal kabiliyet ve kapasitenin değerlendirilmesi · öneri ve tedbirler · güvence beyanları. Başlıklar düzenlenebilir şablon olarak tanımlanır (mevzuat teyidi gerekir).

Mali bilgiler ilk sürümde elle veya Excel şablonuyla girilir.

### 8.3 Gerçekleşme hesabı **[Öneri]**

`Gerçekleşme % = (Gerçekleşen − Başlangıç) / (Hedef − Başlangıç) × 100`

- Gösterge yönü: artan, azalan veya korunan değer. Korunan değer ve hedefin başlangıca eşit olduğu durum ayrı kuralla hesaplanır.
- Hedef gerçekleşmesi, gösterge ağırlıklarıyla hesaplanır.
- Formül ve renk eşikleri uzmanla teyit edilir. **[Açık]**

## 9. Veri girişi **[Öneri]**

- Kısa, adım adım formlar; tek ekranda tek iş
- Otomatik taslak kaydetme ve "kaydedildi" bilgisi
- Alan başında birim ve örnek; hata mesajı alanın yanında ve anlaşılır Türkçe
- Geçen yılın değeri ve bu yılın hedefi girişin yanında görünür
- Excel şablonuyla toplu gösterge aktarımı, kaydetmeden önce önizleme
- Kanıt dosyası ekleme (PDF, Excel, görsel)
- Aynı kaydı iki kişi düzenlerse üzerine sessizce yazılmaz, uyarı verilir
- "Bende bekleyenler" listesi ve e-posta hatırlatmaları

## 10. Raporlama **[Öneri]**

| Rapor | Kime |
|---|---|
| Birim veri girişi tamamlanma durumu | Koordinatör |
| Amaç/hedef/gösterge gerçekleşme tablosu | Koordinatör, üst yönetici |
| Birim bazlı performans özeti | Birim yöneticisi, üst yönetici |
| Sapan göstergeler ve sapma nedenleri | Üst yönetici |
| Yıllara göre gösterge eğilimi | Tümü |

- Belge çıktısı: stratejik plan ve faaliyet raporu **Word (.docx)** ve **PDF** olarak, kapak, içindekiler, tablo numaraları ve kurum logosuyla
- Tablolar **Excel** olarak
- Yayınlanan sürümün çıktısı arşivlenir ve sonradan değişmez

## 11. Arayüz ve kullanılabilirlik

Çok sade, kolay kullanılır, okunabilirliği ve kullanılabilirliği yüksek bir arayüz. **[İstek]**

Ölçülebilir karşılığı **[Öneri]**:

- Gövde yazısı en az 16 px, yüksek kontrast, WCAG 2.1 AA
- Klavyeyle tam kullanım, görünür odak
- Renk tek başına bilgi taşımaz (durumlar metin ve simgeyle de yazılır)
- Sol menüde en fazla 6 ana başlık; her ekranda tek birincil düğme
- İlk kez kullanan personel eğitimsiz bir gösterge değeri girip 3 dakika içinde gönderebilmeli
- Arayüz dili Türkçe

Ana ekranlar: Giriş · Ana sayfa (bekleyen işler) · Stratejik plan · Faaliyet raporu · Raporlar · Yönetim.

## 12. Teknoloji

İstenen: Vue veya React, Express, Node.js, MongoDB. **[İstek]**

| Katman | **[Öneri]** |
|---|---|
| Arayüz | React + TypeScript + Vite |
| Bileşenler | Tailwind CSS + shadcn/ui |
| Form ve doğrulama | React Hook Form + Zod (sunucuyla ortak şema) |
| Metin editörü | TipTap |
| Sunucu | Node.js + Express + TypeScript |
| Veritabanı | MongoDB (işlemler için replica set) + Mongoose |
| Dosya deposu | S3 uyumlu depo |
| Çıktı | `docx` kütüphanesi (Word), HTML'den PDF için Playwright |
| Test | Vitest, Supertest, Playwright |
| Dağıtım | Docker |

Gerekçe: shadcn/ui erişilebilir, sade ve koda dahil edilerek özelleştirilebilen bileşenler sunar; her bileşeni sıfırdan yazmaktan hızlıdır.

Barındırma **[Açık]**: Kamu verisi için yurt içi sunucu veya belediyenin kendi sunucusu gerekebilir.

## 13. Veri modeli (ilk taslak) **[Öneri]**

| Koleksiyon | Temel alanlar |
|---|---|
| `kurumlar` | ad, tür, logo, ayarlar |
| `birimler` | kurumId, ad, üstBirimId, aktif |
| `kullanicilar` | kurumId, ad, eposta, sifreOzeti, roller[{rol, birimId}], 2FA, aktif |
| `oturumlar` | kullaniciId, bitisZamani, iptal |
| `planlar` | kurumId, baslangicYili, bitisYili, surum, durum |
| `planBolumleri` | planId, ustBolumId, sira, baslik, icerik |
| `amaclar` | planId, kod, metin |
| `hedefler` | amacId, kod, metin, sorumluBirimId, isbirligiBirimIds, riskler, stratejiler, maliyet |
| `gostergeler` | hedefId, kod, ad, olcuBirimi, yon, agirlik, baslangicDegeri, yillikHedefler |
| `raporlar` | kurumId, yil, planId, planSurumu, durum, sonTarih |
| `raporBolumleri` | raporId, birimId, baslik, icerik, durum |
| `gerceklesmeler` | raporId, gostergeId, deger, aciklama, sapmaNedeni, ekler, durum |
| `yorumlar` | hedefKayit, kullaniciId, metin |
| `denetimKayitlari` | kurumId, kullaniciId, islem, eski, yeni, zaman |

Ortak alanlar: `kurumId`, oluşturan, güncelleyen, zaman damgaları, kayıt sürümü.

## 14. Teslim aşamaları **[Öneri]**

| Aşama | İçerik | Bitti sayılması için |
|---|---|---|
| 0. Netleştirme | Sorular, mevzuat teyidi, örnek belgeler, ekran taslakları | Bu doküman 1.0 olarak onaylanır |
| 1. Temel | Giriş, kullanıcı, rol, birim, denetim izi | Yetki testleri geçer |
| 2. Stratejik plan | Yapı, editör, onay, sürüm | Gerçek bir plan sisteme girilebilir |
| 3. Faaliyet raporu | Veri toplama, onay, konsolidasyon | Bir birim uçtan uca veri gönderebilir |
| 4. Çıktı ve pano | Word/PDF/Excel, raporlar | Çıktı kurum tarafından kabul edilir |
| 5. Pilot | Gerçek kullanıcılarla deneme, güvenlik testi, yedek dönüş testi | Kritik açık kalmaz |

## 15. Riskler

| Risk | Önlem |
|---|---|
| Mevzuat formatına uymayan çıktı | Aşama 0'da uzman ve örnek belge |
| Word çıktısının beklenen düzende olmaması | Erken prototip |
| Birimlerin sistemi kullanmaması | Sade giriş, pilot, hatırlatmalar |
| Mevcut plan verisinin aktarımı | Excel aktarım şablonu |
| Kapsamın büyümesi | İlk sürüm dışı listesi (2.2) |

## 16. Açık sorular

Öncelikli (cevap gelmeden geliştirmeye başlanmamalı):

1. Performans programı ilk sürüme girsin mi? (Varsayım: yalnızca yıllık hedefler.)
2. Hedef tek bir belediye mi, yoksa birçok belediyeye satılacak bir ürün mü?
3. `xyz.com` yer tutucu gibi görünüyor. Örnek almak istediğiniz gerçek adres nedir? Nesini beğeniyorsunuz? Bu sürüm hiçbir örnek site incelenmeden hazırlandı.
4. Elinizde örnek bir stratejik plan ve faaliyet raporu var mı? Hangi belediye, hangi nüfus grubu?
5. Veri nerede barınacak: bulut, yurt içi sunucu, belediye sunucusu?

Sonraki:

6. Belediyede Active Directory veya e-imza ile giriş beklentisi var mı?
7. Onay akışı yukarıdaki gibi yeterli mi? Başkan yardımcısı ara onayı gerekli mi?
8. Mali veriler elle mi girilecek, bir muhasebe sisteminden mi alınacak?
9. Hedeflenen ilk kullanım tarihi ne? (Faaliyet raporu takvimi Şubat–Nisan döneminde yoğundur.)
10. Kullanıcı ve birim sayısı yaklaşık kaç?
11. Kod bu depoda mı (`fashionOS`, başka bir ürün), yoksa yeni bir depoda mı geliştirilecek? (Öneri: yeni depo.)
