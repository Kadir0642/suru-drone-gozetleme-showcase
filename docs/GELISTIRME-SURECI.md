# Geliştirme süreci: yapay zekâ destekli, izlenebilir çalışma düzeni

Bu belge projenin nasıl yürütüldüğünü anlatır: kim karar veriyor, işi kim yapıyor, çıktılar nasıl denetleniyor ve bir sonucun nereden geldiği nasıl izleniyor.

**Özet:** Tasarım ve mühendislik kararlarını ben veriyorum; kodu alt ajanlar yazıyor, ben review edip onaylıyorum; çapraz model (Claude ↔ GPT) review ve köken izi tutuluyor. Amaç yalnız hız değil, **izlenebilirlik ve doğrulanabilirlik**.

[← README'ye dön](../README.md)

---

## 1. Roller

```mermaid
flowchart TB
    DEV["Geliştirici (ben)<br/>kapsam · öncelik · kararlar · onay"]
    ORK["Orkestratör<br/>(Claude Code ana oturumu)<br/>planlama · görev brifi · değerlendirme"]
    subgraph ALT["Alt ajanlar"]
        IMP["Uygulayıcı<br/>kod + test + anlatım belgesi"]
        REV["Kod review'u<br/>kod değiştirmez"]
        DOC["Belge yazarı"]
        EXP["Deney koşucusu<br/>köken izi denetimi"]
        LIT["Literatür okuyucu<br/>kaynak disiplini"]
    end
    GPT["Bağımsız GPT review'u<br/>(Codex CLI)"]
    DEV -->|"hedef ve kararlar"| ORK
    ORK -->|"görev brifi"| ALT
    ALT -->|"kısa dönüş + ayrıntılı rapor"| ORK
    ORK -->|"çapraz review isteği"| GPT
    GPT -->|"bulgular"| ORK
    ORK -->|"seçenekler + öneri"| DEV
```

- **Geliştirici:** Kapsamı ve öncelikleri belirler. Tasarım ve mühendislik kararlarını seçenekler arasından tek tek verir. Her değişikliği review edip onaylar. Ölçüt tanımlarını onaylayıp dondurur.
- **Orkestratör:** İşi planlar, görev brifini yazar ve uzmanlaşmış alt ajanlara dağıtır. Gelen çıktıları ve review bulgularını değerlendirir. Karar gereken yerde seçenekleri, artı/eksileri ve bir öneriyi hazırlar; kararı kendisi vermez.
- **Alt ajanlar:** Kod, test, belge, deney ve literatür işlerini yapar. Uygulayan ajan ile inceleyen ajan farklıdır.
- **Bağımsız GPT review'u:** Claude ailesinin ürettiğini GPT ailesi, GPT'nin ürettiğini Claude ailesi denetler.

## 2. Görev brifi

Önemli işler kısa ve sabit bir çerçeveyle tarif edilir:

**Hedef → Neden → Sınır → Asla → Bitti sayılır → Kanıt**

Brif yöntemi dikte etmez; hedefi, gerçek kısıtları, kırmızı çizgileri, tamamlanma koşulunu ve kanıt standardını verir. Alt ajan işi bitirince orkestratöre kısa bir özet döner; ayrıntı ayrı bir rapor dosyasına yazılır. Böylece orkestratörün bağlamı şişmez ve her işin kaydı dosyada kalır.

## 3. Araştırmadan karara akış

```mermaid
flowchart LR
    R1["Geniş keşif"] --> R2["Kapsam denetimi<br/>ve sentez"]
    R2 --> R3["Bağımsız review"]
    R3 --> R4["Hedefli araştırma<br/>(yalnız gerekirse)"]
    R4 --> R5["Kritik kaynak<br/>doğrulama"]
    R5 --> R6["Karar paketi"]
    R6 --> R7{"Karar kapısı:<br/>geliştirici onayı"}
    R7 --> R8["Karar kaydı"]
    R8 --> R9["Uygulama"]
```

- Yeni bir araştırma "daha çok kaynak olsun" diye başlatılmaz; hangi açık kararı ya da iddiayı kapatacağı önceden yazılır.
- **Karar kapısı:** ham araştırma çıktıları ve model önerileri karar değildir. Bir teknik karar ancak açık onayımla kesinleşir; gerekçesi, seçenekleri ve kanıt durumuyla birlikte ayrı bir karar kaydına girer. Eski karar silinmez; değişirse gerekçeli bir değişiklik notuyla korunur.
- Kararlar kim tarafından verilebileceğine göre etiketlenir: ekip/mühendislik kararı, danışman teyidi gereken, geçici modelleme varsayımı ya da kanıt/araştırma gereken. Geçici varsayımlar açıkça etiketli tutulur ve kesin karar gibi sunulmaz.

## 4. Review derinliği

Her iş aynı derinlikte incelenmez. İnceleme derinliği işin kritikliğine göre üç katmandadır:

| Katman | Hangi işler | Review |
|---|---|---|
| **K1** | Ölçüt tanımları ve kodu, çekirdek yöntem, karşılaştırma yöntemlerinin uyarlanması, istatistik, karar paketleri | İki model ailesi (Claude + GPT); her tur gerekçeli |
| **K2** | Simülasyon altyapısı, deney koşucusu, veri hattı | Tek bağımsız review + testler |
| **K3** | Demo betikleri, yardımcı araçlar, vitrin ve rapor cilası | En çok bir review turu; sonraki bulgular "bilinen sınırlar" listesine yazılır |

Bitiş koşulu "hiç bulgu kalmadı" değil, katmana göre belirlenmiş tur sayısıdır. Bu kural, küçük işlere orantısız review emeği harcanmasını önlemek için getirildi.

Ayrıca kilometre taşlarında projeye bütün olarak dışarıdan bakan bir mentörlük review'u yapılır.

## 5. Kaynak disiplini

Her dış kaynak iddiası üç işaretten birini taşır:

- **✔** doğrulandı: kaynak açıldı, künye ve kullanılan iddia kontrol edildi
- **✖** desteklenmiyor ya da çelişiyor
- **?** doğrulanmadı ya da eksik doğrulandı

Kurallar:

- Künye, yıl, DOI, rakam ve benchmark hiçbir zaman hafızadan tamamlanmaz; kontrol edilemeyen alan "doğrulanmadı" diye yazılır.
- Hakemli yayın ile ön baskı ayrı tutulur.
- Kaynağa dayanmayan değerlendirme ayrıca "yorum" diye işaretlenir.
- Bir modelin kendi raporunda "doğrulandı" demesi kritik bir karar için tek başına yeterli değildir.
- **Modellerin aynı sonuca varması kanıt sayılmaz;** yalnız neyin araştırılacağına dair bir sinyaldir.

## 6. Değerlendirme ilkeleri

Deneylerin adil olması için üç ilke deney kampanyasından önce sabitlendi:

- **Ölçüt dondurma:** metrik tanımları ve ana başarı ölçütü kampanyadan önce sürümlenip dondurulur. Sonradan yalnız gerekçeli yeni bir sürümle değişir.
- **Eşit ayar bütçesi:** önerilen yöntem ve rakipleri aynı parametre arama bütçesini alır.
- **Kötümser ölçüt:** sonuç kötü görünse bile ölçüt gevşetilmez; ölçülemeyen bir şey varsa ölçülebilir hâle getirilir. Olumsuz sonuçlar da raporlanır.

## 7. Köken izi (provenance)

Sonuç üreten her şey projenin kendi komut satırı aracından çalışır; geçici, kayıt dışı betiklerle sonuç üretilmez. Her koşu:

- bir `meta.json` yazar: komut, amaç, git SHA ve kirli ağaç bayrağı, yapılandırma ve girdi hash'leri, tohumlar, yazılım sürümleri, zaman;
- `RUNLOG.md` dosyasına bir satır ekler.

Yapılandırma dosyalarında her parametre bir köken etiketi taşır (üretici beyanı, bağımsız ölçüm, türetilmiş veya sentetik). Böylece bir grafikteki bir değerin hangi koşudan, hangi kod sürümünden ve hangi varsayımdan geldiği geriye doğru izlenebilir.

Değişiklikler mantıksal birim başına commit edilir; commit mesajında "ne" ve "neden" yazılır.

## 8. Anlatım belgeleri

Kodun tamamını alt ajanlar yazıyor. Bu yüzden her çekirdek modül için ayrıca bir anlatım belgesi hazırlanır:

- satır aralıklı kod turu,
- tasarım kararları ve gerekçeleri,
- "savunmada sorulabilecek sorular".

Belgeyi review edip onaylıyorum. Amaç, sistemi kendi cümlelerimle anlatabilmek ve her tasarım kararını savunabilmek.

## 9. Süreçte yakalanan somut örnekler

- **Ölçüm hatası:** SITL ölçek denemesinde WSL'nin duvar saati kayıyor ve CPU ölçümünü şişiriyordu. Köken kaydı sayesinde fark edildi; ölçüt düzeltildi ve etkilenen koşuların tamamı baştan tekrarlandı.
- **Yanlış yapılandırmaya ait dayanım:** Üretici belgesindeki bir dayanım etiketi ilk taslakta gözetleme profiline yazılmıştı. Üreticinin hesaplayıcısıyla çapraz kontrolde değerin aslında ek bataryalı ve kamerasız bir yapılandırmaya ait olduğu görüldü. O günden beri her dayanım değeri yapılandırmasıyla birlikte yazılıyor.
- **Gerçek veri iddiasının denetimi:** İki bağımsız model denetimi, prototipteki şarjın "sabit süre bekle, tam dolu kalk" diye basitleştirildiğini buldu. Bu, gerçek veri ilkesiyle uyuşmuyordu; yerine inişteki doluluğa bağlı bir şarj modeli tasarlandı.
- **Aşırı çıkarım:** Bir keşif ölçümünden çıkarılan "en fazla şu kadar kazanılabilir" yorumu bağımsız review sonrası geri çekildi.

## 10. Dürüst sınırlar

- Çapraz review'un iki yanındaki modeller farklı ailelerden (Claude ve GPT), ama aralarındaki uzlaşma kanıt değildir; ortak kör noktalar yine de kaçabilir.
- Bu sürecin bir hız ya da verimlilik iddiası yoktur; ölçülmemiştir.
- Bu belge bir yapay zekâ ajanı tarafından taslak olarak yazıldı ve yayından önce benim onayımdan geçer.
