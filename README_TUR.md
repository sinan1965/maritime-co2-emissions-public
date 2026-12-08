# İzmit Körfezi Gemi Trafik Verileri Üzerinde Makine Öğrenmesi ile CO₂ Emisyon Tahmini

## Birleştirilmiş Teknik Proje Raporu — Türkçe Sürüm

Bu rapor, veri keşfi ve hazırlama aşamasından sonra iki ana deney eksenini ayrı ayrı ele alır. Deney A, temel model ve artımlı özellik mühendisliği çalışmasını; Deney B ise motor gücü–sefer süresi çarpımıyla başlayan genişletilmiş modelleme, hata tanılama, özellik mühendisliği ve hiperparametre ayarı çalışmalarını kapsar. İki deney ekseni ayrı metodolojilerini ve sonuçlarını koruyacak şekilde sunulmuştur.

# İzmit Körfezi Gemi Trafik Verileri Üzerinde Makine Öğrenmesi ile CO₂ Emisyon Tahmini

## Teknik Proje Raporu — Türkçe Sürüm

---

# Bölüm I — Veri Keşfi

## 1. Veri keşfi aşamasının amacı ve kapsamı

Veri keşfi aşamasının amacı, emisyon modelleme projesinde kullanılabilir gemi hareketi verilerini anlamak, değişkenlerin niteliğini ve yapısını değerlendirmek, hesaplanmış hedef değişken `Ept`'yi oluşturmak ve sonraki makine öğrenmesi deneyleri için veri temelini hazırlamaktır.

Bu çalışmanın yorumlanmasını belirleyen temel bir ayrım vardır: `Ept`, **formülden türetilmiş bir tahmindir**; bağımsız olarak ölçülmüş bir CO₂ emisyon değeri değildir. Dolayısıyla sonraki modelleme görevi, makine öğrenmesi modellerinin mevcut gemi ve sefer özelliklerinden önceden tanımlanmış hesaplama çerçevesini ne ölçüde yeniden üretebildiğini araştırmaktır. Bu çalışma, gerçek dünyadaki gemi emisyonlarının bağımsız doğrulaması veya yeni bir fiziksel emisyon modelinin geliştirilmesi değildir.

Veri keşfi üç temel soru etrafında yapılandırılmıştır:

1. **Hedef değişkenin dağılımı:** `Ept` nasıl bir dağılıma sahiptir ve özgün ölçeği logaritmik ölçekle karşılaştırıldığında nasıl bir görünüm sunmaktadır?
2. **Formül girdileri arasındaki ilişkiler:** Motor gücü, sefer süresi ve bunlardan türetilen çarpım, hesaplanan hedef değişkenle nasıl bir ilişki içindedir?
3. **Gemi özellikleri ve veri kalitesi:** Gemi özellikleri ve gemi kategorileri veri setinde nasıl temsil edilmektedir; kayıtların yorumlanmasını ve modellenmesini etkileyen veri kalitesi hususları nelerdir?

Bu bölümdeki bulgular, Bölüm II'de açıklanan modelleme tasarımına bağlam sağlamaktadır.

## 2. Kaynak veriler ve gözlem kapsamı

### 2.1 Kaynak kayıtlar

Çalışma veri seti, Nisan, Mayıs ve Haziran 2026 dönemlerini kapsayan altı kaynak tablosundan oluşturulmuştur. Her ay için kaynak materyal kalkış ve bekleme kayıtlarını içermektedir.

Bu aylık kayıtlar, gemi hareketlerinden oluşan ortak bir veri seti oluşturmak üzere bir araya getirilmiştir. Ortaya çıkan gözlemler, mevcut kaynak kayıtlarda yakalanan hareketleri temsil etmektedir; daha uzun bir yıllık dönemdeki tüm gemi faaliyetlerinin eksiksiz temsili olarak yorumlanmamalıdır.

### 2.2 Gözlem birimi ve gemi kimliklendirmesi

Analizde bir gemi ile tekil bir hareket kaydı birbirinden ayrılmaktadır. Bir gemi birden fazla kayıtta yer alabileceğinden gözlem sayısı, farklı gemi sayısına eşit değildir.

`IMO_kodu`, gemi tanımlayıcısı olarak muhafaza edilmiştir. Aynı gemiye ait tekrarlanan gözlemlerin belirlenmesini desteklemekte ve sonraki model doğrulamasında gemi bazında gruplandırma değişkeni olarak kullanılmaktadır. Modelleme deneylerinde tahmin özelliği olarak kullanılmamıştır.

### 2.3 Gözlem dönemi ve kapsam sınırlaması

Mevcut kayıtlar üç aylık bir dönemi kapsamaktadır. Dolayısıyla veri seti, kaynak dönemindeki gemi hareketlerine ilişkin sınırlı bir görünüm sunmaktadır. Gözlemlenen örüntülerin tam bir yıllık döngü, farklı mevsimler veya bu kayıtlarda temsil edilmeyen denizcilik işletme koşulları boyunca nasıl değiştiğini ortaya koymamaktadır.
