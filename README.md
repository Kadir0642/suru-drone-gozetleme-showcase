# Sürü Drone Gözetleme Sistemi — Proje Vitrini

> Birden fazla İHA'nın gerçek ölçekli bir kent alanını uzun süre gözetlediği, görev önceliğine göre kendini yeniden düzenleyen dağıtık bir sürü sistemi. Üç parçası var: simülasyon ortamı, sürü koordinasyon algoritması ve kapsama/verimlilik analizi. Çalışmanın tamamı simülasyonda yürüyor; gerçek harita verisi ve gerçek İHA platformlarının açık verileri kullanılıyor.

**Durum (Kasım 2026): Altyapı ve fizibilite aşaması tamamlandı. Tasarım temeli taslağı hazırlanıp incelendi; kapsama/verimlilik ölçütleri aday sürümde, henüz onaylanıp dondurulmadı. Çekirdek koordinasyon algoritması henüz yazılmadı. Sırada ana simülasyon yazılımı, ardından çekirdek yöntem ve deney kampanyası var.**

**Şu an çalışanlar:**

1. **Python coğrafi simülasyon prototipi** (İzmir Alsancak, OpenStreetMap verisi; batarya, üsse dönüş ve ani araç kaybı senaryosu).
2. **Çoklu İHA PX4 SITL + Gazebo ortamı:** hibrit VTOL ve çok rotorlu araç, her tip ayrı ayrı 8 araca kadar.
3. **Gerçek koordinatlı Gazebo dünyası** (İzmir Alsancak Limanı); araçlar QGroundControl'de haritada izleniyor.

![PX4 SITL + Gazebo: İzmir Alsancak SITL dünyasında asılı duran 8 Holybro X500 modeli](docs/media/gazebo-x500-filo-8.png)

*PX4 SITL + Gazebo, 8 Holybro X500 (PX4 `gz_x500` modeli), İzmir Alsancak SITL dünyası, 2026-11-28. Simülasyondur, saha uçuşu değildir.*

**Kısaca:**

- **Ne:** Araçların bataryası bittiğinde, şarjdan döndüğünde, beklenmedik biçimde kaybolduğunda ya da bölgelerin önceliği değiştiğinde, öncelikli bölgelerin gözetimini kesintisiz sürdürmeye çalışan bir İHA sürüsü. Operatör araçlara tek tek rota vermiyor; yalnız hedef, öncelik ve kısıt veriyor. İleride bunu "şu bölgeyi öncelikli izle" gibi Türkçe komutlarla da yapabilecek.
- **Dürüst durum:** Bu sayfadaki sonuçların hepsi altyapı ve fizibilite sonucudur. Önerilen yöntemin performansını gösteren bir sonuç henüz yok. Simülasyon sonuçları saha sonucu değildir; fiziksel uçuş bu projenin kapsamında değil.
- **Gerçekçilik:** Referans platformlar bir hibrit VTOL (DeltaQuad Evo) ve bir çok rotorlu (Holybro X500 v2). Coğrafya OpenStreetMap'ten geliyor. Her parametrenin kaynağı "üretici beyanı / bağımsız ölçüm / türetilmiş / sentetik" diye ayrı ayrı etiketleniyor.
- **Ne yaptım:** Akademik bitirme/tez projesi. Tasarım ve mühendislik kararlarını ben veriyorum. Kodu ve belgeleri yapay zekâ alt ajanları yazıyor; ben review edip onaylıyorum. Ayrıntı: [Yapay zekâ destekli geliştirme süreci](#yapay-zekâ-destekli-geliştirme-süreci).
- **Sırada:** ana simülasyon yazılımı (gerçek platform profilleri ve haberleşme arayüzüyle), çekirdek dağıtık yöntem, karşılaştırma yöntemleri, ölçütlerin dondurulması ve deney kampanyası.

> **Bu bir vitrin (showcase) reposudur.** Kaynak kod özel (private) bir depoda tutulur ve burada yer almaz; mülakatlarda talep üzerine gösterilebilir. Bu depo projenin özetini, mimarisini, seçilmiş mühendislik kararlarını, yapay zekâ destekli geliştirme sürecini, yol haritasını ve görselleri içerir. Yöntemin ayrıntıları (karar kuralları, parametreler, değerlendirme tasarımı) yayın süreci tamamlanmadığı için paylaşılmaz. Vitrin, proje ilerledikçe güncellenir.

**English summary:** Simulation-only thesis/capstone project: a distributed UAV swarm that keeps priority areas of a real-scale urban area (İzmir Alsancak, Turkey) under persistent watch while vehicles leave to recharge, return or are lost, and while priorities change. **Status:** infrastructure and feasibility work is complete: a Python geospatial prototype, PX4 SITL + Gazebo with a hybrid VTOL and a multirotor (each type run separately with up to 8 vehicles; no mixed fleet yet) and a geo-referenced Gazebo world of İzmir. The design baseline is a reviewed draft; the metric specification is a candidate version, not yet frozen. The core algorithm is not implemented and no performance result exists. Development is AI-assisted: I make the decisions, sub-agents write the code, I review and approve. The source code is private and can be shown on request.

---

## İçindekiler

- [Sonuçlar (şu an ne çalışıyor)](#sonuçlar-şu-an-ne-çalışıyor)
- [Problem ve yaklaşım](#problem-ve-yaklaşım)
- [Kapsam ve kullanım sınırı](#kapsam-ve-kullanım-sınırı)
- [Gerçekçilik: platformlar, coğrafya ve havacılık kısıtları](#gerçekçilik-platformlar-coğrafya-ve-havacılık-kısıtları)
- [Özellikler](#özellikler)
- [Ekran görüntüleri](#ekran-görüntüleri)
- [Mimari](#mimari)
- [Seçilmiş mühendislik kararları](#seçilmiş-mühendislik-kararları)
- [Teknoloji yığını](#teknoloji-yığını)
- [Yol haritası](#yol-haritası)
- [Yapay zekâ destekli geliştirme süreci](#yapay-zekâ-destekli-geliştirme-süreci)
- [Bu depoda neler var?](#bu-depoda-neler-var)
- [Geliştirici](#geliştirici)
- [Lisans](#lisans)

## Sonuçlar (şu an ne çalışıyor)

Aşağıdakilerin hepsi **altyapı, fizibilite ve tasarım taslağı** çalışmasıdır. Hiçbiri koordinasyon algoritmasının ne kadar iyi çalıştığını ölçmez.

| Çalışma | Ne gösterdi | Sınır |
|---|---|---|
| **Spike-0**: Python coğrafi simülasyon prototipi | İzmir Alsancak'ın OpenStreetMap verisi metrik düzleme taşındı ve alan 100 m'lik hücrelere bölündü. 8 araçlı, 8 saatlik bir senaryo tek çekirdekte birkaç saniyede koşuyor; senaryoda batarya, üsse dönüş ve ani araç kaybı var. Aynı tohum aynı kaydı bayt bayt yeniden üretiyor. | Atılabilir prototip. Araç parametreleri yer tutucu. İçindeki basit açık artırma bir **karşılaştırma tabanıdır**, önerilen yöntem değildir. |
| **Çoklu İHA SITL ortamı**: PX4 SITL + Gazebo + QGroundControl | Hibrit VTOL (`gz_standard_vtol`) ve çok rotorlu (`gz_x500`) modeller 1, 2, 4 ve 8 araçta çalıştırıldı; her araç tipi ayrı ayrı denendi. Grafik arayüz açıkken bile gerçek zamanlıya yakın kaldılar ve ertesi gün yinelenen ölçüm kampanyası da geçti. VTOL'de dikey kalkış, sabit kanada geçiş, tur, üsse dönüş ve iniş tamamlandı. Araçlar Python'dan MAVLink ile yönetildi. Başlatma, kapatma ve çoklu araç betikleri testleriyle birlikte tamamlandı. | Ölçümler araçlar asılı dururken alındı; sabit kanat seyri, görev yükü ve kamera sensörü yoktu. Karışık filo (VTOL + çok rotorlu aynı koşuda) henüz denenmedi. |
| **Gerçek koordinatlı Gazebo dünyası**: İzmir Alsancak | Gazebo dünyasının başlangıç noktası Spike-0'daki üs noktasına (Alsancak Limanı) taşındı. Sayısal konum doğrulaması 2 X500 ile yapıldı: PX4'ün bildirdiği konum beklenen noktayla santimetre düzeyinde örtüştü ve QGroundControl araçları haritada doğru yerde gösterdi (gözle teyit edildi). Sonraki demo koşularında bu dünyada her araç tipi ayrı ayrı 8 araca kadar açıldı ve QGroundControl'de izlendi. | Dünya şimdilik düz zemin, bina yok. Sayısal konum doğrulaması yalnız 2 X500 için yapıldı; demo koşuları gözle izlendi. |
| **Tasarım ve ölçüt çalışması** | Kapsama/verimlilik ölçütlerinin spesifikasyonu aday sürümde; yeniden inceleme ve onay bekliyor. Algoritma yazılmadan önce gereken tasarım konularını toplayan bir tasarım temeli taslağı hazırlandı ve iki farklı model ailesince bağımsız olarak incelendi; belge hâlâ taslak durumunda. Referans platformlar seçildi ve üreticinin performans hesaplayıcısıyla farklı yapılandırmalar için ölçüm alındı. Bina yüksekliği için açık lisanslı bir veri kümesi indirildi ve doğrulandı. | Ölçütler aday durumda, henüz **dondurulmadı**; tasarım temeli taslak. Hesaplayıcı çıktısı bağımsız ölçüm değildir, üreticinin hesabıdır. |

**Dürüst okuma:**
- Bu tablo "sistem bu donanımda kurulabiliyor, her araç tipi için ayrı ayrı ölçeklenebiliyor ve tasarım taslağı izlenebilir biçimde hazırlandı" der. "Algoritma iyi çalışıyor" demez.
- Ölçütler deney kampanyasından önce sürümlenip dondurulacak. Bu yüzden bu sayfada hiçbir performans karşılaştırması yok.

## Problem ve yaklaşım

**Problem.** Birden fazla İHA, gerçek bir kent alanını uzun süre gözetliyor. Bölgelerin önemi güne, saate ve operatörün komutlarına göre değişiyor. Araçlar bataryaları azalınca üsse dönüyor, şarj olup geri geliyor. Bazen bir araç hiç haber vermeden kayboluyor. Sistem bu aracın sorumluluğunu kalan araçlara devretmeli ve öncelikli bölgelerin uzun süre gözetimsiz kalmasını önlemeli.

**Neden zor?**
- **Gözetleme ayrık bir görev değil.** Bir bölgeyi bir kez ziyaret etmek işi bitirmiyor, çünkü bölgenin "son görülmeden bu yana geçen süre"si yeniden birikiyor. Yerleşik görev atama yöntemlerinin çoğu ise ayrık görevler için tasarlanmış.
- **Batarya döngüleri sürüyü dalgalandırıyor.** Prototipte araçlar şarj sonrası senkronize oldu ve zaman zaman havada hiç araç kalmadı.
- **Ayrılışlar önceden bilinebiliyor, ama her seferinde her şeyi yeniden dağıtmak pahalı.** Her olayda tüm alanı baştan paylaştırmak araçları gereksiz yere hareket ettiriyor ve sahiplik çalkantısına yol açıyor.
- **Merkez yok.** Koordinasyon dağıtık. Her araç yalnız kendi durumunu ve menzilindeki komşularının mesajlarını biliyor. Haberleşme kötüleştikçe (menzil, kayıp, gecikme) kararların kalitesi de değişiyor.
- **İki araç sınıfı var.** Hibrit VTOL ile çok rotorlu aracın enerji ve hareket profilleri çok farklı. Aynı koordinasyon kuralı ikisinde de anlamlı olmalı.
- **Gerçek veri eksik.** Örneğin Alsancak'taki binaların çok küçük bir kısmında OpenStreetMap yükseklik bilgisi var. Boşluklar açık veriyle ve etiketli varsayımlarla dolduruluyor.

**Yaklaşım (üst düzey).** Alan küçük bölgelere bölünüyor ve her bölgenin kalıcı bir sahibi oluyor. Sahiplik yalnız bir olay olduğunda ve yalnız o olayın etkilediği bölgelerde, araçlar arasında yeniden paylaşımla değişiyor. Bu olaylar planlı ayrılış, şarjdan dönüş, ani kayıp ve öncelik değişimi. Bataryası azalan araç, zorunlu dönüş noktasına gelmeden **önce** bölgelerini yakınındaki araçlara devrediyor; böylece ayrılış sürüye sürpriz olarak yansımıyor. Güvenlik rezervi bir tasarım kısıtıdır: dönüş kuralı rezervi korumak üzere kurulur. Prototipte bu kural belirli test senaryolarında sınandı; bunun ötesinde genel bir garanti iddia edilmiyor. Yöntem, yerleşik dağıtık görev atama yaklaşımları ve merkezi bir referansla aynı koşullarda karşılaştırılacak.

Proje dört yeteneği birlikte ele alıyor:
1. ayrılış ve kayıpta sorumluluğun yeniden paylaşımı,
2. şarjdan dönen aracın en az karışıklıkla geri katılması,
3. öncelik değişimine (Türkçe komut dahil) uyum,
4. araçların şarja dönüş zamanlarının koordinasyonu.

Bunların sonuçları kapsama/verimlilik analizinde birleşiyor.

> Yöntemin ayrıntıları (karar kuralları, parametreler, değerlendirme tasarımı) yayın süreci tamamlanmadığı için burada paylaşılmıyor.

## Kapsam ve kullanım sınırı

Bu bir **gözetleme planlaması** çalışmasıdır: bir araç grubunun alanların izlenmesini nasıl paylaştığı ve yeniden paylaştığı. Hedefi ve öncelikleri insan verir; sistem yalnız araçların nereyi izleyeceğini planlar.

- **Kapsam dışı:** hedef tespiti, hedef tanıma, müdahale ya da angajman işlevleri ve silahla ilgili her türlü yetenek. Proje bunlara yönelmiyor.
- **Yalnız simülasyon:** çalışma açık harita verisiyle simülasyonda yürüyor. Gerçek görüntü ve kişisel veri kullanmıyor. Sahaya hazır ya da operasyonel bir sistem değildir; bu sayfa gerçek dünyada kullanım hakkında bir iddia taşımaz.
- **Kişisel veri:** kent alanının gözetlenmesi gizlilik ve hukuk soruları doğurabilir. Bu sayfa onları değerlendirmez; gerçek bir kullanımdan önce ayrıca değerlendirilmeleri gerekir.

## Gerçekçilik: platformlar, coğrafya ve havacılık kısıtları

Projenin ilkesi şu: senaryolar gerçek ölçekli coğrafyada kurulur, araç profilleri gerçek platformların açık ve doğrulanabilir verilerinden türetilir. Üretici maksimumları ile simülasyon varsayımları birbirine karıştırılmaz. Bunu denetlenebilir kılmak için tek bir "gerçek veri" rozeti yerine her parametreye bir köken etiketi yazılır: **üretici beyanı, bağımsız ölçüm, türetilmiş veya sentetik**.

| Konu | Yaklaşım | Durum |
|---|---|---|
| **Referans platformlar** | Ana sınıf hibrit VTOL: **DeltaQuad Evo** (gözetleme gimbal'lı yapılandırma). İkinci sınıf çok rotorlu: **Holybro X500 v2**; bu araç PX4'ün `gz_x500` modeliyle doğrudan eşleşiyor. İki sınıf için de birer yedek platform belirlendi. | Seçildi. Profil kodu ana simülasyon yazılımında |
| **Enerji ve dayanım** | Dayanım her zaman yapılandırmasıyla (batarya, yük) birlikte yazılır. Üreticinin performans hesaplayıcısıyla farklı yapılandırmalar ve sıcaklıklar için ölçüm alındı. Asılı kalma, seyir ve geçiş gibi kiplerin ayrı güçleri yayımlanmadığı için bunlar açık modelleme varsayımı olarak tutuluyor ve duyarlılıkla sınanacak. | Veri toplandı; model tasarlandı |
| **Batarya, şarj ve üsse dönüş** | Güvenlik rezervi kalan uçuş süresi cinsinden tanımlanıyor; böylece iki araç tipinde aynı anlamı taşıyor. Şarj süresi aracın inişteki doluluğuna bağlı ve iki aşamalı bir şarj eğrisiyle (sabit akım, ardından sabit gerilim) modelleniyor. | Rezerv tasarım kısıtı; prototipte dönüş kuralı belirli test senaryolarında sınandı. Şarj modeli planlı |
| **Coğrafya ve binalar** | OpenStreetMap verisi OSMnx ile alınıyor ve çevrimdışı tekrar için yerel önbellekte tutuluyor. OSM'de neredeyse hiç bulunmayan bina yükseklikleri açık lisanslı (CC BY 4.0) küresel bir bina yüksekliği veri kümesiyle ([3D-GloBFP](https://zenodo.org/records/15487037)) doldurulacak. Bu depoda veri kümesinin kendisi veya ondan üretilmiş görsel yok. Her binada değerin kaynağı kayıtlı tutulacak. | Veri indirildi ve doğrulandı; entegrasyon planlı |
| **Engeller ve rotalar** | Seyir irtifasından yüksek binalar ve uçuşa yasak bölgeler engel sayılıyor. Görev paylaşımı düz çizgi yerine gerçek rota uzunluğunu kullanıyor. | Planlı (yerleşik yol planlama algoritmaları) |
| **İrtifa ve mevzuat** | Türkiye sivil havacılık İHA talimatında (SHT-İHA, md. 15) 120 m, P0/P1 sınıfları için azami uçuş yüksekliği; P2 sınıfı için ise üzerindeki operasyonların ilgili kurumlarla koordinasyon gerektirdiği eşiktir. Ana simülasyonda gözlem irtifasını 120 m altında tutmak bir **modelleme varsayımıdır**; 120 m üstü yalnız ayrı etiketli bir senaryo olarak ele alınıyor. Hukuki yorum yapılmıyor. | Modelleme varsayımı |
| **Haberleşme** | Araç çifti başına menzil, paket kaybı, gecikme ve mesaj bütçesi modelleniyor. Mesaj boyutları gerçek MAVLink 2 çerçevelerinden hesaplanıyor. Telsiz verisinden türetilemeyen kayıp ve gecikme düzeyleri ayrı bir "stres düzeyi" etiketi taşıyor. Paket düzeyinde ağ simülasyonu bilinçli olarak kapsam dışı. | Tasarlandı; kod planlı |
| **SITL'in sınırı** | SITL'deki pil modeli itkiye bağlı değil. Bu yüzden enerji doğrulaması Python katmanında yapılıyor; SITL uçuş davranışını ve otopilotla uyumu doğruluyor. | Bilinen sınır |
| **Gerçeğe aktarılabilirlik** | Koordinasyon yazılımı, aracın üzerindeki yardımcı bilgisayarda (companion computer) çalışabilecek bağımsız bir paket olarak tasarlanıyor ve PX4 ile MAVLink üzerinden konuşuyor. Ajan mantığında simülasyona özgü kısa yol yok. Tezde "simülasyondan gerçeğe geçiş" eksikleri ayrıca listelenecek: HIL, sensör/kamera, telsiz kalibrasyonu, geofence/güvenlik, SHGM izinleri. | Tasarım ilkesi |

Açık bırakılan sınırlar da dürüstçe yazılıyor: GNSS kusursuz kabul ediliyor, bölge öncelik ağırlıkları ve olay sıklıkları sentetik, araç sayısı en çok 8 ve saha tipi çarpışma önleme yok.

## Özellikler

Durum etiketleri: **Çalışıyor** (doğrulandı) · **Kısmen** · **Planlanan**.

| Özellik | Durum |
|---|---|
| Gerçek ölçekli coğrafya: OpenStreetMap → metrik ızgara, çevrimdışı tekrarlanabilir önbellek | Çalışıyor (prototip) |
| Kıyı çizgisinden deniz/kara ayrımı; bölge önem haritası (açık veriden türetilmiş, etiketli varsayım) | Kısmen (yer tutucu ağırlıklar) |
| Batarya ve üsse dönüş; güvenlik rezervini korumak üzere tasarlanmış dönüş kuralı | Çalışıyor (prototip; belirli test senaryolarında sınandı) |
| Ani araç kaybı senaryosu (senaryo girdileri politikadan bağımsız ve tekrarlanabilir; gerçekleşen kayıp politikaya göre değişebilir) | Çalışıyor (prototip) |
| Çoklu araç PX4 SITL + Gazebo (iki araç tipi, her tip ayrı ayrı 8 araca kadar; karışık filo henüz yok), başlatma/kapatma betikleri | Çalışıyor |
| Python'dan çoklu araç komutu (MAVLink) ve QGroundControl ile izleme | Çalışıyor |
| Gerçek koordinatlı Gazebo dünyası (İzmir Alsancak) | Çalışıyor (düz zemin) |
| Her koşu için köken kaydı (komut, git SHA, yapılandırma hash'i, tohumlar, sürümler) | Çalışıyor |
| Gerçek platform verisinden VTOL ve çok rotorlu profiller (parametre başına köken etiketi) | Kısmen (veri toplandı; kod planlı) |
| Bina yüksekliklerinin açık veriyle doldurulması | Kısmen (veri indirildi ve doğrulandı; entegrasyon planlı) |
| OSM binalarının Gazebo dünyasına aktarımı | Planlanan |
| Dağıtık çekirdek koordinasyon algoritması | Planlanan |
| Haberleşme kötüleşmesi modeli (menzil, paket kaybı, gecikme, mesaj bütçesi) | Planlanan |
| Engel farkındalıklı yol planlama (yüksek binalar ve uçuşa yasak bölgeler) | Planlanan |
| Türkçe doğal dil komutu → doğrulanmış makine görevi | Planlanan |
| Kapsama/verimlilik analizi ve tekrarlanabilir deney kampanyası | Planlanan |

## Ekran görüntüleri

Gazebo görüntüleri 2026-11-28 tarihli, İzmir Alsancak SITL dünyasında PX4 SITL + Gazebo ile alındı (harita altlığı içermez). Hepsi simülasyondur, saha uçuşu değildir. 8 araçlı koşular her araç tipi için ayrı ayrı yapıldı; karışık filo (VTOL + X500 aynı koşuda) henüz yok.

**Gazebo: VTOL yakın çekim.** DeltaQuad Evo sınıfı sabit kanatlı VTOL'ü temsil eden PX4 standart VTOL modeli (`gz_standard_vtol`). Model DeltaQuad Evo'nun kendisi değildir; enerji ve dayanım profili Evo üretici verisinden Python katmanında türetiliyor. Simülasyondur, saha uçuşu değildir.

![Gazebo: PX4 standart VTOL modelinin yakın görünümü](docs/media/gazebo-vtol-yakin.png)

**Gazebo: X500 yakın çekim.** Holybro X500 (PX4 `gz_x500` modeli). Simülasyondur, saha uçuşu değildir.

![Gazebo: Holybro X500 modelinin yakın görünümü](docs/media/gazebo-x500-yakin.png)

**Gazebo: 8 VTOL.** Aynı PX4 standart VTOL modelinden 8 araç, asılı durumda. Simülasyondur, saha uçuşu değildir.

![Gazebo: asılı duran 8 PX4 standart VTOL modeli](docs/media/gazebo-vtol-filo-8.png)

**Spike-0: çalışma alanı ve arazi kullanımı.** Python coğrafi simülasyon katmanının prototipi, İzmir Alsancak.

![Spike-0 prototipi: İzmir Alsancak çalışma alanı ve arazi kullanımı](docs/media/spike0-alan-izmir-alsancak.png)

*Harita verisi © [OpenStreetMap katkıda bulunanlar](https://www.openstreetmap.org/copyright), [ODbL](https://opendatacommons.org/licenses/odbl/) lisansı altında.*

## Mimari

İki katman var. Koordinasyon mantığı simülatörden bağımsız olacak ve ortak bir arayüzle iki katmana da bağlanacak. Bu **planlanan mimaridir**: ortak arayüz ve koordinasyon paketi henüz yazılmadı. Ayrıntı: [docs/MIMARI.md](docs/MIMARI.md).

```mermaid
flowchart LR
    NL["Doğal dil komutu (Türkçe)"] --> IR["Ara temsil<br/>bölge · öncelik · zaman aralığı · geçerlilik"]
    IR --> VAL["Doğrulama katmanı"]
    VAL --> COORD["Dağıtık koordinasyon<br/>(araç başına ajan, yerel bilgi)"]
    OSM["OpenStreetMap (OSMnx)<br/>+ açık bina yüksekliği verisi"] --> L1
    SPEC["Gerçek platform verisi<br/>→ VTOL / çok rotorlu profili<br/>(parametre başına köken etiketi)"] --> L1
    SPEC --> L2
    COORD <--> API{{"Ortak simülatör arayüzü"}}
    API <--> L1["Katman 1: Python coğrafi simülasyon<br/>istatistiksel deneylerin tamamı<br/>+ haberleşme modeli"]
    API <--> L2["Katman 2: PX4 SITL + Gazebo<br/>seçilmiş senaryolarda doğrulama ve demo"]
    L1 --> MET["Kapsama / verimlilik analizi"]
    L2 --> QGC["QGroundControl (izleme, MAVLink)"]
```

- **Katman 1 (Python):** Gerçek koordinatlarda çalışan, sabit adımlı ve deterministik bir ajan simülasyonu. Hızlı olduğu için çok sayıda senaryo ve tekrar burada koşulacak. Haberleşme modeli de bu katmanda olacak. Şu an çalışan kısmı Spike-0 prototipidir; ana yazılım planlı.
- **Katman 2 (PX4 SITL + Gazebo):** Gerçek otopilot yazılımı. Ortam ve çoklu araç tesisatı çalışıyor; seçilmiş koordinasyon senaryolarının gerçek uçuş dinamiği ve otopilot davranışı altında da uygulanabilir kaldığının kontrolü planlı. Sonraki adımda araçlar arası koordinasyon mesajları gerçek bir protokolle taşınacak; araya menzile göre paket düşüren bir katman konacak.
- **Ortam:** Windows 11 üzerinde WSL2 / Ubuntu 24.04. Gazebo arayüzü GPU ile çiziliyor.

## Seçilmiş mühendislik kararları

Kararlar gerekçe ve kanıtlarıyla birlikte ayrı bir karar kaydında tutuluyor (private). Kısa özet:

| # | Karar | Neden |
|---|---|---|
| C-01 | **İki katmanlı simülasyon:** istatistik Python'da, doğrulama ve demo SITL'de | Adil karşılaştırma çok sayıda senaryo ve tekrar gerektiriyor. 3B SITL'de bu hacim pratik değil. |
| C-02 | **Coğrafya OpenStreetMap'ten (OSMnx)**, yerel önbellekle | Gerçek ölçek ve çevrimdışı tekrarlanabilirlik. Eksik bina yükseklikleri etiketli kaynakla dolduruluyor. |
| C-03 | **PX4 SITL, WSL2 / Ubuntu 24.04 üzerinde** | Önce ölçüldü, sonra karar verildi. ArduPilot yedek olarak tutuluyordu; PX4 ölçek denemesinde kabul ölçütlerini karşılayınca bırakıldı. Dual-boot da gerekmedi. |
| C-07 | **Dağıtık koordinasyon** | Operatör yalnız hedef, öncelik ve kısıt veriyor; kararları araçlar haberleşerek alıyor. Merkezi planlayıcı sistemin parçası değil, yalnız karşılaştırma referansı. |
| C-08 | **Engel farkındalıklı yol planlama** | Rotalar düz çizgi değil. Görev paylaşımı gerçek rota uzunluğunu kullanıyor. Destekleyici bir modül; yerleşik algoritmalar kullanılacak. |
| C-09 | **Ana araç sınıfı hibrit VTOL, ikincisi çok rotorlu; otopilot PX4** | Görev hem dikey kalkış ve asılı kalma hem verimli uzun seyir istiyor. Her iki tipin de SITL'de ayrı ayrı 8 araca kadar çalıştığı ölçüldü. |
| C-10 | **Haberleşme modeli Katman 1'de**, SITL'de seçilmiş senaryolarla gösterim | Dağıtık kararlar haberleşmeye bağlı; bu yüzden haberleşmenin kötüleşmesi sonucun parçası. Ağ simülatörü düzeyi bilinçli olarak kapsam dışı. |
| C-11 | **Çekirdek yöntem ailesi:** kalıcı bölge sahipliği + yalnız etkilenen bölgelerde olay tetikli yeniden paylaşım + ayrılıştan önce devir | Önceden bilinebilen ayrılışlar sürüye sürpriz olarak yansımamalı ve her olayda tüm alan baştan paylaştırılmamalı. Ajanlar yalnız yerel bilgiyle karar veriyor. |
| C-12 | **Gerçeğe aktarılabilirlik ilkesi** | Simülatör yalnız ortak arayüzün arkasında; koordinasyon paketi yardımcı bilgisayarda çalışabilecek biçimde ve PX4 ile MAVLink konuşuyor. Fiziksel uçuş kapsam dışı; ilke yalnız yazılımın taşınabilirliğini hedefliyor. |

**Değerlendirme ilkeleri** (deneylerden önce sabitlendi):
- **Ölçüt dondurma:** metrik tanımları ve ana başarı ölçütü kampanyadan önce sürümlenip dondurulur. Sonradan yalnız gerekçeli yeni bir sürümle değişir.
- **Eşit ayar bütçesi:** önerilen yöntem ve rakipleri aynı parametre arama bütçesini alır.
- **Kötümser ölçüt:** sonuç kötü görünse bile ölçüt gevşetilmez. Olumsuz sonuçlar da raporlanır.

## Teknoloji yığını

| Alan | Araçlar |
|---|---|
| Coğrafi simülasyon | Python 3.12, NumPy, SciPy, pandas, GeoPandas, Shapely, OSMnx |
| Veri ve yapılandırma | Parquet (ham konum kaydı), JSONL (olaylar), TOML (yapılandırma; her parametre köken etiketli) |
| Görselleştirme | Matplotlib, Pillow |
| Otopilot ve 3B simülasyon | PX4 Autopilot SITL, Gazebo (gz-sim 8), QGroundControl |
| Araç haberleşmesi | MAVLink 2, pymavlink |
| Ortam | Windows 11 + WSL2 / Ubuntu 24.04; dizüstü (i7-13650HX, 32 GB RAM, RTX 3050 6 GB) |
| Test ve köken izi | pytest; her koşu için `meta.json` + `RUNLOG.md` |
| Geliştirme süreci | Git/GitHub, Claude Code (orkestratör + alt ajanlar), Codex CLI (bağımsız GPT review) |

## Yol haritası

Yaklaşık bir yıllık bir bitirme/tez projesi. Ayrıntılı iş planı private depoda.

**Tamamlandı**
- [x] Literatür taraması; en yakın çalışmaların özgün kaynaklarından doğrulanması
- [x] Spike-0: Python coğrafi simülasyon prototipi (İzmir Alsancak)
- [x] 8 araçlı PX4 SITL + Gazebo ölçek denemesi (her araç tipi ayrı ayrı) ve SITL tesisatı
- [x] Gazebo dünyasının İzmir Alsancak koordinatlarına taşınması
- [x] Çekirdek yöntem ailesinin seçilmesi (karar kaydı)
- [x] Ölçüt spesifikasyonu: aday sürüm (inceleme ve onay bekliyor; dondurulmadı)
- [x] Tasarım temeli taslağı ve iki model ailesinden bağımsız review'u (taslak durumunda)
- [x] Referans platformların seçimi ve üretici hesaplayıcısıyla ölçüm
- [x] Bina yüksekliği veri kaynağının seçimi, indirilmesi ve doğrulanması

**Sırada**
- [ ] Ana simülasyon yazılımı: platform profilleri, şarj modeli, haberleşme arayüzü, köken izi
- [ ] Çekirdek dağıtık koordinasyon algoritması ve karşılaştırma yöntemleri
- [ ] Ölçütlerin dondurulması, pilot deney, deney kampanyası
- [ ] Haberleşme kötüleşmesi deneyleri

**Planlanan**
- [ ] OSM binalarının Gazebo dünyasına aktarımı; engel farkındalıklı rota
- [ ] Türkçe doğal dil → görev arayüzü
- [ ] Seçilmiş senaryoların SITL'de doğrulanması; araçlar arası mesajların gerçek protokolle gösterimi
- [ ] Açık kaynak karşılaştırma ortamının yayımı (lisans ve tarih ayrıca duyurulacak)
- [ ] Kapsama/verimlilik analizi ve tez

## Yapay zekâ destekli geliştirme süreci

**Tasarım ve mühendislik kararlarını ben veriyorum; kodu alt ajanlar yazıyor, ben review edip onaylıyorum; çapraz model (Claude ↔ GPT) review ve köken izi tutuluyor.** İş akışı yazılı kurallarla yönetiliyor. Amaç yalnız hız değil, **izlenebilirlik ve doğrulanabilirlik**. Ayrıntı: [docs/GELISTIRME-SURECI.md](docs/GELISTIRME-SURECI.md).

- **Orkestratör + alt ajanlar.** Ana oturum (Claude Code, Claude Opus) planlıyor, görev brifi yazıyor ve işleri uzmanlaşmış alt ajanlara dağıtıyor. Alt ajanlar kod yazıyor, kod review'u yapıyor, belge yazıyor, deney koşuyor ve literatür okuyor.
- **Çapraz review.** Bir model ailesinin ürettiğini diğeri bağımsız olarak denetliyor: Claude'un çıktısını GPT (Codex CLI üzerinden), GPT'ninkini Claude inceliyor. Kritik kararlarda iki ailenin de review'u bekleniyor. Modellerin aynı sonuca varması kanıt sayılmıyor.
- **Karar kapısı.** Ham araştırma çıktıları ve model önerileri karar değil. Bir teknik karar ancak benim açık onayımla kesinleşiyor ve gerekçesi ve kanıtıyla birlikte ayrı bir karar kaydına giriyor.
- **Kaynak disiplini.** Her dış iddia "doğrulandı / desteklenmiyor / doğrulanmadı" olarak işaretleniyor. Künye, yıl ve rakam hiçbir zaman hafızadan tamamlanmıyor; kontrol edilemeyen alan "doğrulanmadı" diye yazılıyor.
- **Köken izi.** Sonuç üreten her koşu bir `meta.json` yazıyor (komut, amaç, git SHA + kirli ağaç bayrağı, yapılandırma ve girdi hash'leri, tohumlar, sürümler) ve `RUNLOG.md`'ye bir satır ekliyor.
- **Anlatım belgeleri.** Her çekirdek modül için satır satır kod turu, tasarım kararları ve "savunmada sorulabilecek sorular" içeren bir belge hazırlanıyor. Böylece sistemi kendi cümlelerimle anlatabiliyorum.

**Kim ne yaptı?**

| | Ben (geliştirici) | Yapay zekâ ajanları |
|---|---|---|
| Yön ve kararlar | Kapsamı ve öncelikleri belirliyorum; tasarım ve mühendislik kararlarını seçenekler arasından tek tek veriyorum; metrik tanımlarını onaylayıp donduruyorum | Seçenekleri, artı/eksileri ve bir öneriyi sunar; karar vermez |
| Kod ve belge | Her değişikliği review edip onaylıyorum; üretici hesaplayıcısı ölçümlerini kendim alıyorum | Kodu, testleri, belgeleri ve araştırma raporlarını yazar |
| Denetim | Bulguları değerlendirip hangilerinin uygulanacağına karar veriyorum | Farklı model ailesiyle bağımsız review; kilometre taşlarında projeye dışarıdan bakan mentörlük review'u |

**İncelemelerin ve kontrollerin yakaladığı somut örnekler:**
- **Ölçüm hatası:** SITL ölçek denemesinde WSL'nin duvar saati kayıyor ve CPU ölçümünü şişiriyordu. Ölçüt düzeltildi ve etkilenen koşuların tamamı baştan tekrarlandı.
- **Yanlış yapılandırmaya ait dayanım:** Üretici belgesindeki bir dayanım etiketi ilk taslakta gözetleme profiline yazılmıştı. Üreticinin hesaplayıcısıyla çapraz kontrolde bu değerin aslında ek bataryalı ve kamerasız bir yapılandırmaya ait olduğu görüldü. O günden beri her dayanım değeri yapılandırmasıyla birlikte yazılıyor.
- **Gerçek veri iddiasının denetimi:** İki bağımsız model denetimi, prototipteki şarjın "sabit süre bekle, tam dolu kalk" diye basitleştirildiğini buldu. Bu, gerçek veri ilkesiyle uyuşmuyordu; yerine inişteki doluluğa bağlı şarj modeli tasarlandı.
- **Aşırı çıkarım:** Bir keşif ölçümünden çıkarılan "en fazla şu kadar kazanılabilir" yorumu bağımsız review sonrası geri çekildi.

**Dürüst sınırlar.** Çapraz review'un iki yanındaki modeller farklı ailelerden (Claude ve GPT), ama aralarındaki uzlaşma kanıt değildir ve ortak kör noktalar yine de kaçabilir. Bu sürecin bir hız ya da verimlilik iddiası yoktur; ölçülmemiştir. Bu sayfanın metni bir yapay zekâ ajanı tarafından taslak olarak yazıldı ve yayından önce benim onayımdan geçer.

## Bu depoda neler var?

```text
suru-drone-gozetleme-showcase/
├── README.md
├── LICENSE
└── docs/
    ├── MIMARI.md               # İki katmanlı mimari, ortak arayüz, veri akışı
    ├── GELISTIRME-SURECI.md    # Yapay zekâ destekli çalışma düzeni
    └── media/                  # Ekran görüntüleri
```

Bu depoda **kaynak kod bulunmaz**. Kaynak kod, deney yapılandırmaları, karar kayıtları ve raporlar private depoda; mülakatlarda talep üzerine gösterilebilir.

## Geliştirici

**Kadir Kacır** · [LinkedIn](https://www.linkedin.com/in/kadir-kac%C4%B1r-247412325/)

Akademik bitirme/tez projesi, danışman gözetiminde. Tasarım ve mühendislik kararlarını ben veriyorum, alt ajanların yazdıklarını review edip onaylıyorum ve projeyi yapay zekâ orkestrasyonlu bir iş akışıyla (orkestratör + alt ajanlar, çapraz model review) uçtan uca yürütüyorum. Kaynak kod ve süreç belgeleri mülakatlarda istek üzerine gösterilip ayrıntılı anlatılabilir.

## Lisans

**Tüm hakları saklıdır.** Bu beyan yalnız bu depodaki özgün içeriği (metinler, diyagramlar, kendi ürettiğim görseller) kapsar. Bu depo açık kaynak değildir; yalnızca portföy ve inceleme amacıyla herkese açıktır. Özgün içerik izinsiz kullanılamaz, kopyalanamaz veya dağıtılamaz.

Üçüncü taraf içerik kendi lisans koşullarına tabidir ve bu beyanın kapsamında değildir: örneğin OpenStreetMap verisi (© OpenStreetMap katkıda bulunanlar, ODbL), harita altlıkları ve PX4/Gazebo modelleri. Ayrıntı: [LICENSE](LICENSE).

Açık kaynak karşılaştırma ortamı ayrı, planlanan bir proje çıktısıdır: lisansı ve yayım tarihi ayrıca duyurulacak ve yukarıdaki ifadenin kapsamında değildir.
