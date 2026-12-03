# etap-guc-akisi-arastirmasi
ETAP Yük Akışı (Load Flow) analizi, çözüm yöntemleri, görsel uyarı sistemi ve akademik erişim üzerine teknik araştırma.
# ETAP Yük Akışı (Load Flow) Teknik Araştırması

**ETAP (Electrical Transient Analyzer Program)**; Operation Technology, Inc. (OTI) tarafından geliştirilen ve 2021 yılında Schneider Electric bünyesine katılan elektriksel dijital ikiz platformunun, güç sistemlerindeki kararlı hal bara gerilimlerini, faz açılarını, akımları, aktif/reaktif güç akışlarını, kayıpları ve ekipman yüklenme sınırlarını hesaplayan çekirdek analiz modülüdür.

Endüstriyel ve ticari güç sistemlerinde **IEEE Std 3002.2-2018** rehberliğiyle uyumlu etüt süreçlerinde kullanılan bu modül; *Adaptive Newton-Raphson*, *Newton-Raphson*, *Fast-Decoupled* ve *Accelerated Gauss-Seidel* çözücülerini etkileşimli tek hat şeması ve renk kodlu uyarı mekanizmasıyla birleştirir.

> **Not:** Konuya ilişkin sayısal doğrulama ve kullanım ölçeği verilerinin büyük bölümü üretici belgelerine dayanmaktadır; yazılımlar arası standart karşılaştırmalar sınırlıdır. Ayrıca 30 günlük ücretsiz Demo sürümü kurumsal e-posta gerektirir, kaydetme kısıtı taşır ve resmi ders veya bitirme projelerinde kullanılamaz.

---

## İçindekiler

1. [ETAP ve Elektriksel Dijital İkiz Platformu](#1-etap-ve-elektriksel-dijital-i̇kiz-platformu)
2. [Yük Akışı (Load Flow) Analizi Temelleri](#2-yük-akışı-load-flow-analizi-temelleri)
3. [Sayısal Çözüm Yöntemleri ve Mühendislik Modellemesi](#3-sayısal-çözüm-yöntemleri-ve-mühendislik-modellemesi)
4. [Görsel Takip, Uyarı Sistemi ve Uygulama Akışı](#4-görsel-takip-uyarı-sistemi-ve-uygulama-akışı)
5. [Rakip Yazılım Karşılaştırması](#5-rakip-yazılım-karşılaştırması)
6. [Öğrenci ve Akademik Erişim Kanalları](#6-öğrenci-ve-akademik-erişim-kanalları)
7. [Kaynakça ve Veri Kaynakları](#7-kaynakça-ve-veri-kaynakları)

---

## 1. ETAP ve Elektriksel Dijital İkiz Platformu

* **Tarihçe:** 1985 yılında Irvine, Kaliforniya'da kurulan ETAP / Operation Technology, Inc. (OTI), başlangıçta MS-DOS ortamında ticari ve nükleer santral analizleri için geliştirilmiş; zamanla tam yaşam döngüsü sunan bir **"Elektriksel Dijital İkiz"** platformuna dönüşmüştür. *(Kaynak: ETAP Kurumsal Verileri)*
* **Schneider Electric Birleşmesi:** 16 Kasım 2020'de imzalanan anlaşmayla başlayan kontrol hissesi alım süreci 28 Haziran 2021'de tamamlanmıştır. ETAP, donanım üreticisinden bağımsız (*vendor-agnostic*) yazılım satıcısı statüsünü korumaktadır. *(Kaynak: Schneider Electric Basın Bülteni, 28 Haziran 2021)*
* **Kullanım Ölçeği:** 40'tan fazla ülkede 50.000'i aşkın lisans, 10.000'den fazla küresel kuruluş ve yaklaşık 1.000 ETAP Power Lab / üniversite lisansı ile kullanılmaktadır. *(Kaynak: ETAP Kurumsal Verileri)*

---

## 2. Yük Akışı (Load Flow) Analizi Temelleri

* **Amaç:** Kararlı hal (*steady-state*) koşullarında bara gerilimlerini, faz açılarını, hat akımlarını, aktif/reaktif güç akışlarını, kayıpları ve ekipman yüklenme sınırlarını hesaplar.
* **Senaryolar:** Normal işletme, maksimum/minimum yük, tekil ekipman devreden çıkması (*contingency*, örneğin bir trafo veya fider arızası) ve gelecek kapasite artışı durumlarında canlı şebeke testi riski olmadan simülasyon yapılmasını sağlar. *(Kaynak: IEEE Std 3002.2-2018)*
* **Standart ve Doğrulama (V&V):**
  * Etüt şartname şablonları doğrudan **IEEE Std 3002.2-2018** standardını referans alır.
  * **ISO 9001:2015** sertifikasına sahiptir; her sürüm öncesinde Yük Akışı programı için **1.500'den fazla** V&V test senaryosu çalıştırılır. *(Kaynak: ETAP V&V Load Flow Verification Report)*
  * R.N. Dhar (6 baralı) ve Anderson-Fouad (9 baralı) ders kitabı örneklerinde tüm çözüm yöntemlerinde **%1'in altında** sapma bildirilmiş; harici bir vaka çalışması özetinde ETAP ile PSS/E güç akışı verileri arasında **0,5'in altında** fark aktarılmıştır. *(Kaynak: ETAP V&V / Vaka Çalışması Özeti)*

---

## 3. Sayısal Çözüm Yöntemleri ve Mühendislik Modellemesi

### Çözücü Algoritmalar ve Varsayılan Parametreler
* **Desteklenen Yöntemler:** *Adaptive Newton-Raphson*, *Newton-Raphson*, *Fast-Decoupled* ve *Accelerated Gauss-Seidel*. ETAP 21.0.1 Study Case ekranında öne çıkan ana seçenekler *Newton-Raphson*, *Adaptive Newton-Raphson* ve *Fast-Decoupled* yöntemleridir. *(Kaynak: ETAP 21.0.1 User Guide)*
* **Başlangıç Koşulları ve Ön Adım:** Newton-Raphson yöntemlerinin başlangıç bara gerilimlerine yüksek duyarlılığı nedeniyle ETAP, NR ve Adaptive NR öncesinde sağlam başlangıç değerleri üretmek için otomatik olarak birkaç **Gauss-Seidel iterasyonu** çalıştırır.
* **Varsayılan Sınırlar:** Maksimum **99 iterasyon** ve ardışık iterasyonlar arasındaki bara güç farkını (MW ve Mvar) denetleyen **0,0001 pu** hassasiyet (*precision*). *(Kaynak: ETAP 21.0.1 User Guide)*
* **Açı Düzeltmesi (`MaxIniAngDiff`):** Girilen başlangıç açısı ile trafo faz kaymasından hesaplanan açı arasındaki fark varsayılan **10°** eşiğini aştığında hesaplanan açı otomatik kullanılır.
* **Topoloji:** Radyal ve ring (*loop*) sistemlerde sınırsız bara kapasitesi sunar, beş seviyeli otomatik hata kontrolü uygular ve 3 fazlı ağlarla 1 fazlı panel/UPS alt sistemlerini eşzamanlı çözer (tek fazlı alt sistemlerde ring yapı tespit edilirse uyarı vererek hesaplamayı sonlandırır).

### Modül Yetenekleri Özeti

| Modül veya Yetenek | Temel Yöntem / Mimari | Öne Çıkan Mühendislik Uygulamaları | Ölçek ve Entegrasyon |
| :--- | :--- | :--- | :--- |
| **Standart Yük Akışı (Load Flow)** | Adaptive NR, NR, Fast-Decoupled, Accelerated GS | Gerilim düşümü, kayıp analizi, LTC/OLTC, 3+1 faz eşzamanlı çözüm | Radyal/ring, sınırsız bara, 5 seviyeli hata kontrolü |
| **Dengesiz Yük Akışı (Unbalanced)** | Akım enjeksiyon (*current-injection*) yöntemi | Asimetrik hat kuplajı, tek/çift açık faz arızası, PV/evirici kontrolü | 100.000 bara, çoklu CPU, ayrı birleşik AC/DC seçeneği, Python raporu |
| **Zaman Domaini (Time-Domain)** | Saatlik/dakikalık ve milisaniye ölçekli kararlı hal çözümü | 8760 yıllık profil, güneş otopark verimi, akıllı evirici, STATCOM, SVC, VFD | CSV profil aktarımı, çok yıllık yük büyüme tahmini, Python raporu |
| **Gerçek Zamanlı (Online / PSMS)** | Canlı SCADA veya State Estimation verisi | Load Flow Comparator ile saha ölçümü ve simülasyon kıyaslaması | Sahadan anlık dijital ikiz ve çalışma yükü güncellemesi |

*(Kaynak: ETAP Yük Akışı Teknik Dokümantasyonu ve ETAP 21.0.1 User Guide)*

### Ekipman Modelleme Özellikleri
* **Kaynaklar ve Generatörler:** *Swing*, gerilim regüleli ve regülesiz modlar; izokron veya *droop* hız regülatörü; AVR, Mvar veya güç faktörü (PF) kontrollü ikaz sistemleri.
* **Trafolar:** İki ve üç sargılı trafolarda otomatik kademe değiştiriciler (**LTC/OLTC**) ile faz kaydırıcı trafolar desteklenir; LTC kademe konumu sonraki kısa devre hesaplamalarına empedans etkisini yansıtmak üzere aktarılabilir.
* **Yük ve Senaryo Yönetimi:** 10 yükleme kategorisi, global/bireysel bara eşzamanlılık (*diversity*) faktörleri, sürekli/aralıklı/yedek çalışma için talep (*demand*) faktörleri, sıcaklık ve tolerans düzeltmeleri, Configuration Manager (*Base Data* vs. *Revision Data*) ve şema değiştiğinde yeniden simülasyon yapan **AutoRun** özelliği.

---

## 4. Görsel Takip, Uyarı Sistemi ve Uygulama Akışı

### Tek Hat Şeması ve Renk Kodlu Uyarı Sistemi (`Alert View`)
* **Sembol ve Birim Kontrolü:** IEC veya ANSI sembol standartları seçilebilir; sonuç birimleri (örneğin kV veya %) değiştirilebilir.
* **Gri (Enerjisiz):** Kesici açıldığında, ekipman devre dışı bırakıldığında veya motor çalışma durumu değiştirildiğinde enerjisiz kalan hat ve alt sistemler şemada otomatik olarak gri renge döner.
* **Eflatun (Magenta - Marginal):** Study Case içindeki marjinal eşiği aşan bileşenler (örnek bir endüstriyel koordinasyon raporunda bara ve kablo yüklenmeleri için **%95** eşik).
* **Kırmızı (Critical):** Kritik sınırı aşan bara, trafo, kablo, koruma cihazı veya generatörler (örnek raporda **%100** eşik; bir eleman her iki eşiği de karşılıyorsa yalnızca kritik uyarı gösterilir).
* **Generatör Özel Uyarıları:** Anma MW aşımı, aşırı/düşük ikaz ($Q_{max}/Q_{min}$) ve *Swing* modundaki generatörün şebekeden aktif güç çektiğini gösteren $P < 0$ ters güç uyarıları.
* **Raporlama:** **Load Flow Result Analyzer** çoklu çalışma senaryolarını baz rapora göre kıyaslar; sonuçlar Microsoft Excel, Crystal Reports® veya üçüncü parti CAD ortamlarına aktarılabilir.

*(Kaynak: ETAP 21.0.1 User Guide ve Örnek Endüstriyel Koordinasyon Raporu)*

### 4 Adımda Uygulama Akışı
1. **Tek Hat Şemasının Kurulması (`Edit Mode`):** Şebeke (*Power Grid*), bara, trafo, kablo ve motor/yük elemanları çalışma alanına yerleştirilir; bağlantı pinleri kırmızıya döndüğünde bağlantılar kurulur.
2. **Ekipman Verilerinin Girilmesi:** Anma gerilimi (kV), MVA/kVA gücü, kablo empedansı, motor yüklenme oranı (%) ve trafo *Auto LTC* hedef barası tanımlanır.
3. **Çalışma Senaryosunun Ayarlanması (`Load Flow Study Case`):** Çözüm yöntemi, maksimum iterasyon (99), hassasiyet (0,0001 pu), yükleme kategorisi ve kritik/marjinal uyarı yüzdeleri seçilir.
4. **Simülasyon ve Sonuç Analizi:** `Run Load Flow` komutuyla hesaplama başlatılır; tek hat şemasındaki akışlar, `Alert View` renk kodları ve `Result Analyzer` tabloları incelenir.

---

## 5. Rakip Yazılım Karşılaştırması

Aşağıdaki tablo, resmi bağımsız tek bir kıyaslama setinden ziyade sektörel kariyer rehberleri ve yazılım dokümantasyonlarından derlenmiştir:

| Yazılım | Birincil Uzmanlık Alanı | Çözüm ve Ölçek Odağı | Mühendislik Kullanım Notu |
| :--- | :--- | :--- | :--- |
| **ETAP** | Endüstriyel tesisler, EPC tasarım, ark flaşı ve koruma koordinasyonu | AC/DC, dengesiz 100.000 bara, tek hat ve görsel uyarı odaklı | Endüstriyel tesis ve EPC tasarım etütlerinde öne çıkar |
| **PSS/E (Siemens)** | Büyük ölçekli iletim planlama ve şebeke bağlantı etütleri | Fazör domeninde dinamik analiz, 200.000+ bara kapasitesi | İletim planlama ve şebeke operatörü çalışmalarında yaygındır |
| **DIgSILENT PowerFactory** | İletim, dağıtım, endüstriyel sistem, harmonik ve araştırma | Geniş şebeke ve yenilenebilir entegrasyon modellemesi | İletim, dağıtım ve akademik çalışmalarda çok yönlü araçtır |
| **PSCAD** | Elektromanyetik geçici rejim (EMT) ve anahtarlama analizi | Küçük-orta ölçek, zaman domeninde gelişmiş evirici/IBR modeli | Yenilenebilir enerji ve IBR şebeke bağlantılarında öne çıkar |
| **MATLAB / Simulink** | Akademik araştırma, özel yük akışı/OPF scriptleri ve kontrol | Kod ve blok tabanlı özelleştirilebilir matematiksel ortam | Standart tesis raporlaması yerine algoritma prototiplemeye uygundur |

---

## 6. Öğrenci ve Akademik Erişim Kanalları

* **30 Günlük Ücretsiz ETAP Demo:** Kurumsal e-posta adresi gerektirir; proje kaydetmeyi devre dışı bırakır, yazdırma ve veri aktarımını sınırlar ve ETAP kurallarına göre resmi üniversite bitirme projelerinde veya tezlerde kullanılamaz.
* **ETAP Power Lab / Academia:** 4 yıllık Elektrik Mühendisliği eğitimi veren akredite kurumlara en fazla **25 eşzamanlı kullanıcılı** ağ lisansı ve 3 yıl teknik destek sağlar (`powerlab@etap.com`). Kurum lisansı edindikten sonra öğrenciler yazılımı akademik çerçevede ücretsiz kullanabilir.
* **Kulüp ve Laboratuvar Erişimi:** ETAP akademi belgelerinde öğrenci kulüplerine özel bağımsız bir lisans türü veya 25 kullanıcı ötesinde bireysel ev erişimi tanımlanmadığından, erişim için bölüm laboratuvarında mevcut Power Lab / Academia lisanslarının kontrol edilmesi gerekir. *(Kaynak: ETAP Power Lab / Academia Dokümantasyonu)*

---

## 7. Kaynakça ve Veri Kaynakları

* Operation Technology, Inc. (OTI). *ETAP 21.0.1 User Guide - Load Flow Analysis*. Irvine, CA: OTI.
* Operation Technology, Inc. (OTI). *ETAP V&V Load Flow Verification Report*. Irvine, CA: OTI. *(Üretici verileri bağımsız/akademik kaynaklarla birlikte değerlendirilmelidir.)*
* IEEE Power & Energy Society. *IEEE Std 3002.2-2018: IEEE Recommended Practice for Conducting Load Flow Studies for Industrial and Commercial Power Systems*. New York: IEEE, 2018.
* Schneider Electric. *Schneider Electric completes the acquisition of ETAP to become the global leader in electrical digital twin software solutions* [Basın Bülteni], 28 Haziran 2021.
* ETAP Kurumsal ve Akademik Belgeleri, [https://etap.com/](https://etap.com/).
* PSS/E, DIgSILENT PowerFactory, PSCAD ve MATLAB/Simulink teknik dokümantasyonları ile sektörel karşılaştırma kaynakları.
