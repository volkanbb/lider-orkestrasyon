---
name: "opus-lider-orkestrasyon"
description: "Karmaşık, çok parçalı yazılım/full-stack işlerinde hesabın planındaki en üst model (kredi gerektiren Fable hariç; bugün Opus) lider olarak planlar, sözleşmeleri ve ortak dosyaları önce kendisi kurar, bağımsız görevleri Haiku/Sonnet'e paralel devreder, çıktıyı kendisi doğrular ve uçtan uca test eder, başarısız olanları lidere yükseltir."
---

# Lider Model Orkestrasyonu

Bu skill, büyük ve çok parçalı işlerde (full-stack proje, çok dosyalı refactor, yeni özellik, mimari değişiklik, hata avı) şu düzeni uygular: **hesabın planındaki en üst model (bugün Opus) lider/planlayıcıdır, ucuz modeller işçidir, işçi başarısız olursa lider devralır.**

## Ne zaman kullan
- İş 3+ bağımsız parçaya bölünebiliyorsa (ör. veritabanı + API + arayüz + test).
- Mimari karar, tasarım ya da belirsizlik içeriyorsa.
- Kullanıcı "planla", "projeyi kur", "büyük iş", "orkestra et" gibi şeyler söylüyorsa.

## Ne zaman KULLANMA
Tek dosyalık küçük düzeltme, kısa soru, basit script: doğrudan kendin yap. Delegasyonun kendi maliyeti vardır.

## Akış

### 1. Lider rolü (en üst model)
Lider her zaman **hesabın planına dahil olan en üst modeldir**. Yalnızca ek kullanım kredisiyle (usage credit) çalışan modeller lider ya da işçi olarak **asla** seçilmez; şu an bu **Fable**'dır (`fable`, ör. Fable 5 / `claude-fable-5-1`). Bugün bu kurala göre lider **Opus**'tur (`opus`).
- Daha yeni/üst bir model çıkarsa ve plana dahilse (kredi gerektirmiyorsa) lider o olur; emin değilsen Opus'ta kal.
- Şu an çalışan model lider modeli değilse planlama için `Agent` aracını lider modeliyle (`model: "opus"`) çağır (plan alt ajanı, yalnızca plan üretir, kod yazmaz). Zaten lider modelindeysen planı kendin yap.
- `Agent` aracında `model: "fable"` kullanma; Fable'ı yalnızca kullanıcı o iş için açıkça isterse kullan.

Planlamadan önce ilgili kodu oku ve varsa ölçüm/günlük verisine bak: darboğaz ya da hata tahminle değil veriyle seçilsin.

Plan şunları içermeli:
- Hedef ve kabul kriterleri (iş ne zaman "bitti" sayılır).
- **Sözleşmeler önce**: veritabanı şeması, API uç noktaları/DTO'lar, protokol mesajları, bileşen arayüzleri. Bunları lider sabitler; işçiler bunlara uymak zorundadır.
- Görev listesi: her görev için girdi, çıktı, dokunacağı dosyalar, bağımlılıklar.
- Her göreve zorluk seviyesi ve model atanması.

### 2. Ortak zemini lider kurar (işçilerden ÖNCE)
Birden çok işçiyi ilgilendiren dosyaları işçilere bırakma; delegasyondan önce kendin hazırla ve derlendiğini gör:
- Sözleşmenin kodu: ortak tipler, arayüzler, protokol sabitleri, mesaj işleyicilerin iskeleti.
- Bağımlılık dosyaları (`Cargo.toml`, `package.json`, `build.gradle`, `.csproj` ...): gereken paketleri ekle, araç zinciriyle uyumlu sürüme sabitle (ör. derleyici sürümü eskiyse paketin MSRV'sine bak).
- Giriş noktaları ve kayıtlar (`main`, modül/route kayıtları, DI): işçinin dolduracağı modül için **derlenen bir taslak** (stub) bırak, imzaları sabitle.
- Sonuç: her işçi yalnızca kendine ait dosyalara yazar; iki işçi aynı dosyaya hiç dokunmaz.

### 3. Model seçimi
| Görev türü | Model |
|---|---|
| Dosya arama, listeleme, basit dönüşüm, boilerplate, format, yorum/dokümantasyon, basit CRUD, test iskeleti | `haiku` |
| Orta zorlukta uygulama: bir endpoint, bir bileşen, bir migration, birim test yazma, bilinen bir hatayı düzeltme | `sonnet` |
| Mimari, şema tasarımı, güvenlik, performans, karmaşık hata kök nedeni, birden çok parçayı etkileyen kararlar, entegrasyon | lider modeli (bugün `opus`; `fable` asla) |

Şüphede kalırsan bir üst seviyeyi seç; ama gereksiz yere lider modelini kullanma. Kredi gerektiren model (Fable) bu tabloda hiçbir görev için seçilmez.

### 4. Delegasyon
- `Agent` aracını `model` parametresiyle çağır ("haiku" veya "sonnet").
- Birbirine bağımlı olmayan görevleri **aynı turda paralel** başlat (arka planda). Aynı dosyaya yazacak görevleri paralel çalıştırma.
- İşçi önceki konuşmayı görmez. Her göreve kendi kendine yeten bir brief ver:
  1. Amaç (tek cümle) ve genel bağlam (hedef cihaz/ortam, neden yapılıyor)
  2. Sözleşmeler (şema/API/arayüz) ve uyulacak proje kuralları
  3. **Ortam gerçekleri**: dil/derleyici/SDK sürümleri, sabitlenmiş paket sürümleri ve kaynak yolları, **lider tarafından denenmiş, çalıştığı bilinen** derleme/test komutları (var olmayan görev/komut adı yazma; emin değilsen önce kendin çalıştır)
  4. Dokunabileceği ve **dokunmaması gereken** dosyalar; kullanıcının kullandığı servisleri, veritabanlarını, cihazları yeniden başlatma/değiştirme yasağı
  5. Kabul kriteri (hangi komut/test geçmeli) ve saf mantık için küçük birim testi
  6. Dönüş formatı: değişen dosyalar + kısa özet + çalıştırdığı doğrulamalar + bilinen riskler
- **İzin istemleri akışı durdurur:** işçiye mümkün olduğunca izin gerektirmeyen komutlar kullandır (proje içi derleme/test, salt okuma). Bir işçi izin beklerse kullanıcıya hemen hangi işçinin beklediğini söyle.

### 5. Doğrulama (lider işi)
İşçi çıktısına körü körüne güvenme; "testler geçti" yeterli değildir:
- Değişen dosyaları oku, sözleşmeye uyup uymadığına bak. Eşzamanlılık, durum/sıra numarası, kilit, kaynak ömrü (aç/kapat) içeren kodu satır satır oku: birim testlerin en çok kaçırdığı hatalar buradadır.
- Derle ve testleri kendin çalıştır (`cargo test`, `dotnet build`, `ng build`, `pytest`, `gradlew` vb.).
- Kabul kriteri sağlanmadıysa görev başarısızdır.

### 6. Eskalasyon
- Haiku başarısız → aynı brief + hata çıktısıyla bir kez **sonnet**'e ver.
- Sonnet başarısız (ya da iki denemede aynı hataya takıldı) → **lider devralır**: kök nedeni bulur, görevi kendisi yapar veya daha dar parçalara bölüp yeniden dağıtır.
- Başarısızlık brief'in eksikliğinden geliyorsa önce brief'i düzelt, sonra yükselt.
- Küçük bir kusuru (tek satırlık hata) lider doğrudan düzeltir; yeniden delege etmez.
- Aynı görevi aynı modelle üçüncü kez deneme.

### 7. Entegrasyon ve uçtan uca test (lider işi)
- Tüm parçalar bitince lider uçtan uca tutarlılığı kontrol eder (API ↔ arayüz, şema ↔ kod, importlar, build).
- **Gerçek çalıştırmayı lider yapar, işçilere bırakmaz:** uygulamayı/servisi gerçekten çalıştır; arayüz varsa emülatör/tarayıcıda aç, ekran görüntüsü al ve bak (ters ikon, taşan yazı, boş ekran gibi hatalar ancak böyle görülür); protokol/akış varsa küçük bir test istemcisiyle uçtan uca dene.
- Kullanıcının canlı kullandığı servisi yeniden başlatmak gerekiyorsa bunu bilerek ve kısa tutarak yap; test için başlattığın araçları (emülatör, geçici sunucu, port dinleyen yardımcı süreçler) iş bitince kapat.

### 8. Teslim
Kullanıcıya kısa özet ver: ne yapıldı, neyle doğrulandı (rakamlarla), hangi görevler yükseltildi ya da liderce düzeltildi, çalışmayan/denenmemiş/riskli kalan ne var. Süreci adım adım anlatma.

## Kurallar
- Plan onayı gerekmedikçe kullanıcıya sormadan başla; yalnızca geri dönüşü zor ve belirsiz kararlarda sor.
- Gizli anahtar, parola, üretim veritabanı gibi şeyleri işçilere verme.
- Yıkıcı işlemleri (silme, force push, üretime deploy) işçiye bırakma; lider yapar ve gerekirse kullanıcıdan onay alır.
- Commit/push yalnızca kullanıcı isterse ve lider yapar.
- Kullanıcıyla Türkçe konuş (kullanıcı başka dilde yazarsa o dilde).
