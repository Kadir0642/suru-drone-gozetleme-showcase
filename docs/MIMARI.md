# Mimari

Bu belge sistemin üst düzey yapısını anlatır: iki simülasyon katmanı, aralarındaki ortak arayüz, ajan–kanal–simülatör ayrımı ve doğal dil komutlarının sisteme giriş yolu. Koordinasyon yönteminin iç mantığı (karar kuralları, parametreler, mesaj içerikleri) yayın süreci tamamlanmadığı için burada yer almaz.

> **Durum:** Mimari kararlar verildi; çekirdek koordinasyon algoritması ve ana simülasyon yazılımı henüz yazılmadı. Aşağıda "planlı" diye geçen parçalar tasarım düzeyindedir. Bu belgedeki hiçbir şey saha sonucu değildir; çalışmanın tamamı simülasyondadır.

[← README'ye dön](../README.md)

---

## 1. Genel bakış

Sistem dört bloktan oluşur:

1. **Görev girişi:** operatörün hedef, öncelik ve kısıtları. İleride Türkçe doğal dil komutlarıyla da verilecek.
2. **Dağıtık koordinasyon:** her araçta bir ajan. Kararları araçlar kendi aralarında haberleşerek alır; merkezi bir planlayıcı yoktur.
3. **Simülasyon:** iki katman. Hızlı Python coğrafi simülasyonu ve PX4 SITL + Gazebo.
4. **Analiz:** kapsama/verimlilik ölçütleri.

```mermaid
flowchart TB
    subgraph GIRIS["Görev girişi"]
        OP["Operatör: hedef · öncelik · kısıt"]
        NL["Türkçe doğal dil komutu (planlı)"]
    end
    subgraph KOORD["Dağıtık koordinasyon"]
        A1["Ajan 1"]
        A2["Ajan 2"]
        AN["Ajan N"]
    end
    subgraph SIM["Simülasyon (ortak arayüzün arkasında)"]
        L1["Katman 1: Python coğrafi simülasyon"]
        L2["Katman 2: PX4 SITL + Gazebo"]
    end
    GIRIS --> KOORD
    KOORD <--> SIM
    L1 --> MET["Kapsama / verimlilik analizi"]
```

## 2. İki katmanlı simülasyon

| | Katman 1: Python coğrafi simülasyon | Katman 2: PX4 SITL + Gazebo |
|---|---|---|
| **Rolü** | İstatistiksel deneylerin tamamı (ana yazılım planlı; Spike-0 prototipi çalışıyor) | Seçilmiş senaryolarda uygulanabilirlik kontrolü (planlı) ve demo; çoklu araç ortamı çalışıyor |
| **Neden** | Adil karşılaştırma çok sayıda senaryo ve tekrar ister; bu katman hızlı ve deterministik | Gerçek otopilot yazılımı ve uçuş dinamiği altında davranışı görmek |
| **Coğrafya** | OpenStreetMap verisi (OSMnx), metrik ızgara, çevrimdışı önbellek | Gerçek koordinatlara oturtulmuş Gazebo dünyası (İzmir Alsancak) |
| **Araçlar** | Gerçek platform verisinden türetilen VTOL ve çok rotorlu profilleri | PX4'ün hibrit VTOL ve çok rotorlu modelleri |
| **Haberleşme** | Haberleşme modeli (menzil, kayıp, gecikme, mesaj bütçesi) | Araçlar arası mesajların gerçek bir protokolle taşınması (planlı) |
| **Enerji** | Enerji ve şarj modeli burada doğrulanır | SITL'in pil modeli itkiye bağlı değildir; enerji doğrulaması için kullanılmaz |

İki katman birbirinin yerine geçmez. Katman 1 "yöntemler ortalamada ve kötü koşullarda nasıl davranıyor?" sorusunu yanıtlar. Katman 2 "seçilmiş senaryolar gerçek otopilot yazılımıyla da uygulanabilir mi?" sorusunu yanıtlar.

## 3. Ortak simülatör arayüzü

> **Planlanan mimari:** ortak arayüz ve koordinasyon paketi henüz yazılmadı; bu bölüm tasarım hedefini anlatır.

Koordinasyon mantığı simülatörden bağımsız olacak. İki katmana da aynı ortak arayüz üzerinden bağlanacak. Hedeflenen sonuçlar:

- aynı ajan kodu hem Python katmanında hem SITL'de çalışabilmeli;
- deneylerde yöntemler aynı simülasyon koşullarında karşılaştırılmalı;
- simülatör değişse bile koordinasyon kodu değişmemeli.

```mermaid
flowchart LR
    AG["Ajan (koordinasyon paketi)"] <--> IF{{"Ortak arayüz"}}
    IF <--> P["Python simülasyon bağdaştırıcısı"]
    IF <--> S["PX4 / MAVLink bağdaştırıcısı"]
    S <--> PX4["PX4 SITL (Gazebo)"]
```

## 4. Ajan – kanal – simülatör ayrımı

Mimari üç rolü birbirinden ayırır:

- **Ajan:** bir aracın koordinasyon mantığı. Yalnız yerel bilgiyle karar verir: kendi durumu ve menzilindeki komşulardan gelen mesajlar.
- **Kanal:** araçlar arası haberleşme. Ajan başka araçlar hakkında bilgiyi yalnız bu yoldan alır. Kanal, haberleşmenin kötüleşmesini (menzil, paket kaybı, gecikme) modelleyebilir.
- **Simülatör:** dünyanın, araç hareketinin ve enerjinin modeli. Ajanın doğrudan erişemediği "gerçek durum" burada tutulur.

Bu ayrımın kuralları (gerçeğe aktarılabilirlik ilkesi):

1. Ajan mantığında simülasyona özgü kısa yol yoktur. Ajan simülatör paketini içe aktarmaz.
2. Ajan zamanı kendisine dışarıdan verilen bir saatten okur; böylece simülasyon zamanı ile gerçek zaman aynı kodla çalışır.
3. Ajan diğer araçlar hakkında bilgiyi yalnız kanal yolundan alır; simülatörün tuttuğu küresel duruma bakamaz.

```mermaid
flowchart LR
    subgraph ARAC1["Araç 1"]
        AJ1["Ajan"]
    end
    subgraph ARAC2["Araç 2"]
        AJ2["Ajan"]
    end
    AJ1 <-->|"mesajlar"| CH["Kanal<br/>(menzil · kayıp · gecikme)"]
    CH <-->|"mesajlar"| AJ2
    CLK["Enjekte edilen saat"] --> AJ1
    CLK --> AJ2
    AJ1 <-->|"komut / telemetri"| SIMU["Simülatör<br/>(ortak arayüzün arkasında)"]
    AJ2 <-->|"komut / telemetri"| SIMU
```

`yorumum:` Bu ayrım iki işe yarar. Birincisi, dağıtık yöntemin "yalnız yerel bilgi" varsayımını kodun yapısıyla korur; bir ajanın yanlışlıkla küresel bilgiye erişmesi mimari olarak zorlaşır. İkincisi, koordinasyon paketinin ileride gerçek bir aracın yardımcı bilgisayarına taşınabilmesini sağlar.

## 5. Haberleşme katmanları

| Düzey | Nerede | Kapsam |
|---|---|---|
| **Haberleşme modeli** | Katman 1 | Araç çifti başına menzil, paket kaybı, gecikme ve mesaj bütçesi. Yöntemler kötüleşen haberleşme düzeylerinde karşılaştırılır. Mesaj boyutları gerçek MAVLink 2 çerçevelerinden hesaplanır. |
| **Gerçek protokolle gösterim** | Katman 2 (planlı) | Araçlar arası koordinasyon mesajları gerçek bir protokolle taşınır; araya menzile göre paket düşüren bir katman konur. Seçilmiş senaryolarda doğrulama içindir. |
| **Ağ simülatörü düzeyi** | — | Bilinçli olarak kapsam dışı (paket düzeyinde ağ ve yönlendirme simülasyonu). |

Telsiz verisinden türetilemeyen kayıp ve gecikme değerleri ayrı bir "stres düzeyi" etiketiyle işaretlenir; bu etiket değerin gerçek bir telsiz verisinden geldiği anlamına gelmez.

## 6. Doğal dil → görev akışı (planlı)

Operatör ileride "şu bölgeyi öncelikli izle" gibi Türkçe komutlar verebilecek. Komut koordinasyona doğrudan gitmez; önce sabit bir ara temsile çevrilir, sonra doğrulanır.

```mermaid
flowchart LR
    NL["Türkçe komut"] --> PARSE["Ayrıştırma"]
    PARSE --> IR["Ara temsil<br/>bölge · öncelik · zaman aralığı · geçerlilik süresi"]
    IR --> VAL{"Doğrulama"}
    VAL -->|"geçerli"| COORD["Dağıtık koordinasyon"]
    VAL -->|"belirsiz / geçersiz"| BACK["Koordinasyona iletilmez"]
```

- **Ara temsil:** komutun makinece işlenebilir biçimi. Bölge, öncelik, zaman aralığı ve geçerlilik süresini içerir.
- **Doğrulama:** ara temsil koordinasyona ulaşmadan önce denetlenir. Geçersiz ya da belirsiz bir komut araçlara iletilmez.
- **Ayrıştırma yöntemi** (kural tabanlı, dil modeli ya da hibrit) ve belirsiz ya da çelişen komutların nasıl ele alınacağı henüz açık kararlardır.
- İlk sürüm Türkçe komutları destekler; İngilizce sonraki sürümde eklenir.

## 7. Gerçeğe aktarılabilirlik

Fiziksel uçuş bu projenin kapsamında değildir. Yine de koordinasyon yazılımı gerçek bir araca taşınabilecek biçimde tasarlanır:

- Koordinasyon paketi, aracın üzerindeki yardımcı bilgisayarda (companion computer) çalışabilecek bağımsız bir paket olarak hazırlanır.
- Paket otopilotla (PX4) MAVLink üzerinden konuşur. SITL'de ve gerçek araçta aynı kod yolunun kullanılması bir doğrulama hedefidir.
- Tezde "simülasyondan gerçeğe geçiş" için hazır olanlar ve eksikler ayrıca listelenecek: HIL, sensör/kamera, telsiz kalibrasyonu, geofence/güvenlik, sivil havacılık izinleri.

Bu ilke yeni bir çıktı eklemez; yalnız yazılımın taşınabilirliğini hedefler.

## 8. Çalışma ortamı

- Windows 11 üzerinde WSL2 / Ubuntu 24.04.
- PX4 Autopilot SITL, Gazebo, QGroundControl; araçlar Python'dan MAVLink (pymavlink) ile yönetilir.
- Tek bir dizüstü bilgisayar. Ortam, iki araç tipinin her biriyle ayrı ayrı 8 araca kadar çoklu araç SITL'i çalıştırabildiği ölçüldükten sonra seçildi; karışık filo henüz denenmedi.

---

Harita verisi © [OpenStreetMap katkıda bulunanlar](https://www.openstreetmap.org/copyright) (ODbL).
