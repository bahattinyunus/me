# 01. Kimyasal Süreçler ve Mineral Darboğazlar

Küresel nadir toprak elementleri (NTE) arzındaki tekel, maden rezervine sahip olmaktan ziyade atomik yarıçapları ve kimyasal davranışları birbirine son derece benzeyen **17 elementi %99,999 (5N) saflıkta ayırabilme ve rafine edebilme** mühendisliğine dayanır.

NTE grubu; 15 lantanit elementine ek olarak benzer kimyasal özellikler gösteren **Skandiyum (Sc)** ve **İtriyum (Y)** elementlerinden oluşur. Periyodik tabloda atom numarası arttıkça değerlik elektronlarının $4f$ alt kabuğuna dolması ve iç çekirdek yükünü yeterince perdeleyememesi sonucu **Lantanit Büzülmesi (Lanthanide Contraction)** meydana gelir. Bu fiziksel olgu, komşu NTE iyonlarının neredeyse özdeş iyonik yarıçaplara ve +3 yükseltgenme basamağına sahip olmasına yol açarak klasik kimyasal ayırma yöntemlerini işlevsiz kılar.

---

## Üretim ve Rafinasyon Akış Şeması

```mermaid
flowchart LR
    A["Ham Cevher\n(Bastnazit / Monazit / İyonik Kil)"] --> B["Fiziksel Zenginleştirme\n(Kırma, Öğütme, Manyetik Ayırma, Flotasyon)"]
    B --> C["Kimyasal Parçalama\n(Asit Kavurma / Alkali Parçalama / Yerinde Liç)"]
    C --> D["Çok Kademeli Solvent Ekstraksiyonu (SX)\n(Yüzlerce Mikser-Çöktürücü Hücresi)"]
    D --> E["Çöktürme ve Kalsinasyon\n(%99,999 / 5N Saf NTE Oksitleri)"]
    E --> F["Metalurjik İndirgeme\n(Eriyik Tuz Elektrolizi / Kalsiyotermik İndirgeme)"]
    F --> G["Son Ürünler\n(NdFeB Mıknatıs, Savunma, Pil, Katalizör)"]
```

---

## 1. Cevher Türüne Göre Kimyasal Parçalama (Liç ve Kavurma)

Cevher fiziksel olarak (kırma, öğütme, manyetik ayırma ve flotasyon) zenginleştirildikten sonra, NTE'leri mineralin kristal yapısından koparıp sulu çözeltiye almak için cevher tipine göre üç ana hidrometalurjik yöntem uygulanır:

| Cevher Tipi | Başlıca Kaynak | Kimyasal Reaktif ve Koşullar | Süreç Özeti |
| :--- | :--- | :--- | :--- |
| **Bastnazit** | Bayan Obo (İç Moğolistan), Mountain Pass (ABD), Beylikova (Türkiye) | Derişik $H_2SO_4$ / 400–500 °C | Konsantre cevher döner fırınlarda sülfürik asitle kavrulur; flor ve karbonat yapıları parçalanır. Su liçi ile NTE'ler çözünebilir sülfat formuna geçer. |
| **Monazit** | Avustralya, Hindistan, Brezilya | Derişik $NaOH$ / 140–150 °C | Fosfatlı mineral sodyum hidroksitle reaksiyona sokulur. Fosfat trisodyum fosfat ($Na_3PO_4$) olarak ayrılırken NTE'ler hidroksit formuna geçer; ardından $HCl$ ile çözündürülür. |
| **İyon Adsorpsiyon Killeri** | Güney Çin (Jiangxi, Guangdong) | $(NH_4)_2SO_4$ veya $MgSO_4$ çözeltisi | Ağır NTE'ler (Dy, Tb) kil minerallerinin yüzeyine zayıf iyonik bağlarla tutunmuştur. Toprak kazılmadan açılan sondaj kuyularından çözelti basılarak **yerinde liç (In-Situ Leaching)** yapılır. |

### Hafif ve Ağır NTE Ayrımı
* **Hafif NTE'ler (LREE):** Lantan (La), Seryum (Ce), Praseodimyum (Pr), Neodimyum (Nd) — genellikle Bastnazit ve Monazit yataklarında bol bulunur.
* **Ağır NTE'ler (HREE):** Disprozyum (Dy), Terbiyum (Tb), İtriyum (Y) vb. — yüksek sıcaklığa dayanıklı kalıcı mıknatıslar, jet motorları ve güdüm sistemleri için vazgeçilmezdir; küresel arzın ezici çoğunluğu Güney Çin'deki iyon adsorpsiyon killerinden gelir.

---

## 2. Çin'in Asıl Üstünlüğü: Çok Kademeli Solvent Ekstraksiyonu (SX)

Çözeltiye alınan karışık NTE iyonlarını tek tek ayırmak, tüm değer zincirinin en mühendislik yoğun ve yüksek giriş bariyerli halkasıdır. 1970'lerde Çinli kimyager **Xu Guangxian** tarafından geliştirilen **Kademeli Karşıt Akımlı Ekstraksiyon Teorisi (Cascade Extraction Theory)**, NTE ayrıştırmasını laboratuvar ölçeğinden endüstriyel seri üretime taşımıştır.

### Çalışma Prensibi
1. **İki Fazlı Sistem:** Birbiriyle karışmayan iki sıvı faz kullanılır:
   * **Sulu Faz:** Karışık NTE iyonlarını içeren asidik çözelti.
   * **Organik Faz:** Kerosen içinde seyreltilmiş asidik organofosfor özütleyiciler — özellikle **P507 (HEH/EHP)** ve **D2EHPA**.
2. **Ayırma Faktörü ($\beta$) ve Yüzlerce Mikser-Çöktürücü:** Komşu iki NTE'nin (örneğin Praseodimyum ve Neodimyum) organik faza geçme eğilimleri arasındaki oran (ayırma faktörü) çok küçüktür ($\beta \approx 1{,}4 - 1{,}6$). Tek bir temasla saf ayrım mümkün olmadığından çözelti, birbirine seri bağlı **yüzlerce mikser-çöktürücü (mixer-settler)** hücresinden karşıt akımlı olarak geçirilir.
3. **Saponifikasyon (Sabunlaştırma):** Organik fazın iyon tutma kapasitesini artırmak ve reaksiyon sırasında pH dengesini korumak için amonyak ($NH_3 \cdot H_2O$) veya sodyum hidroksit ($NaOH$) ile ön işlem uygulanır.
4. **Sıyırma (Stripping), Çöktürme ve Kalsinasyon:** Organik faza alınan hedef element, yüksek derişimli asit ($HCl$) ile sulu faza geri sıyrılır; ardından okzalik asit ($H_2C_2O_4$) veya amonyum bikarbonat ($NH_4HCO_3$) ile çöktürülür ve 800–1000 °C'de kalsine edilerek **%99,999 (5N)** saflıkta NTE Oksitlerine ($RE_2O_3$) dönüştürülür.

---

## 3. Metalurjik İndirgeme ve Çevresel Maliyetler

Elde edilen saf oksitlerin (örneğin Neodimyum oksit — $Nd_2O_3$) elektrikli araç motorları, rüzgâr türbinleri ve savunma elektroniğindeki $Nd_2Fe_{14}B$ kalıcı mıknatıslarında kullanılabilmesi için saf metale indirgenmesi gerekir:

| Aşama | Kullanılan Yöntem / Reaktif | Amaç ve Çıktı |
| :--- | :--- | :--- |
| **Eriyik Tuz Elektrolizi** | Florür banyosu ($NdF_3 - LiF$) içinde 1000 °C üzeri elektroliz | Oksit formunu saf Neodimyum ($Nd$) veya Praseodimyum-Neodimyum ($PrNd$) alaşımına indirgemek. |
| **Kalsiyotermik İndirgeme** | Yüksek erime noktalı ağır NTE'ler için kalsiyum ($Ca$) metali ile vakum altında reaksiyon | Terbiyum ($Tb$), Disprozyum ($Dy$) ve Gadolinyum ($Gd$) gibi elementleri yüksek saflıkta metal külçeye çevirmek. |
| **Çevresel Yan Etkiler** | Amonyum sülfat, hidroflorik asit ($HF$), radyoaktif Toryum ($Th$) ve Uranyum ($U$) atıkları | 1 ton NTE oksidi üretimi; binlerce metreküp asidik gaz, amonyak azotu yüklü atık su ve düşük düzeyli radyoaktif atık havuzu üretir. |

---

## 4. Stratejik Çıkarım: Neden Tekel Kırılamıyor?

Çin'in NTE rafinasyonundaki hakimiyeti (%85–90 küresel işleme payı) yalnızca kimyasal tariflere sahip olmasından kaynaklanmaz. Bu tekel dört yapısal katmanla korunur:

1. **Yerinde Reaktif Ekosistemi:** Sülfürik asit, $HCl$, P507, okzalik asit ve amonyak gibi ağır kimyasalların düşük maliyetli ve entegre yerel üretimi.
2. **Ölçek ve Süreç Mühendisliği:** Yüzlerce kademeli solvent ekstraksiyon hattını kesintisiz denge noktasında (steady-state) işletebilecek kurumsal bilgi birikimi (*know-how*).
3. **Çevresel Regülasyon Arbitrajı:** Batılı ülkelerin sıkı çevre ve radyoaktif atık regülasyonları nedeniyle üstlenemediği ağır ekolojik maliyetin on yıllar boyunca içselleştirilmesi.
4. **Dikey Entegrasyon:** Maden → Oksit → Metal → Mıknatıs → Elektrik Motoru zincirinin tamamının aynı ulusal sınırlar içinde toplanması.

> İlgili vaka analizi: [Eskişehir Beylikova NTE Sahası](../cases/eskisehir_beylikova_nte.md)
