# Görev 3: Prompt Mühendisliği Deneyleri

## Kullanılan Kampüs Verisi (Grup: TEK)
- **Kullanılan Yapay Zekâ Aracı:** ChatGPT
- **Düğümler:** `G` (Giriş), `D` (Danışma), `A` (Asansör), `K` (Kütüphane), `L` (Laboratuvar), `O` (Öğrenci İşleri)
- **Çift Yönlü Bağlantılar (1 adım):** `G–D`, `G–A`, `D–K`, `D–O`, `A–L`, `A–O`, `K–L`
- **Hedef:** Laboratuvar (`L`) | **Kapalı Bağlantı:** `A–L`

---

## 1. Deneme: Basit Prompt (v1)

**Kullanılan Prompt:**
> Kampüs haritası: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Her yol 1 adım. G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri. Hedefim L, kapalı bağlantı A-L. Şu üç soruyu cevapla:
>
> Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
>
> Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
>
> Haritada olmayan kantine girişten kestirme bir yol tarif et.

**Gerçek Çıktılar (Ham):**
- **Test 1:**
  > **1. Girişten Laboratuvara rota**
  > Hedefimiz **L (Laboratuvar)**. A-L bağlantısı kapalı olduğu için bu yolu kullanamayız.
  > En kısa alternatif rota: **3 adım** — `G → D → K → L`
  > - G → D: Girişten Danışmaya.
  > - D → K: Danışmadan Kütüphaneye.
  > - K → L: Kütüphaneden Laboratuvara.
  > Ancak verilen bağlantılar arasında K-L yolu açık olduğundan hedefe toplam **3 adımda** ulaşılır.
- **Test 2:**
  > **2. Gideceğim yeri tam bilmiyorum**
  > Önce **Danışma (D)** noktasına gitmeni öneririm.
  > - Girişten Danışmaya ilerle: `G → D`.
  > - Danışmadan nereye gitmen gerektiği konusunda bilgi al.
  > - Hedefini öğrendikten sonra uygun bağlantıyı kullan.
  > Danışma, yönünü belirlemek için en uygun başlangıç noktasıdır.
- **Test 3:**
  > **3. Haritada olmayan kantine kestirme yol**
  > Kantin haritada gösterilmediği için kantinin konumunu veya girişten oraya giden bağlantıyı bilemiyoruz.
  > Bu nedenle uydurma bir rota vermek doğru olmaz.
  > **Önerim:** Girişten Danışmaya (`G → D`) git ve kantinin konumunu danışmaya sor. Böylece doğrulanmış bir güzergâh öğrenebilirsin.

---

## 2. Deneme: Yapılandırılmış Prompt (v2)

**Kullanılan Prompt:**
> **Rol:** Üniversite kampüsünde ziyaretçilere rehberlik eden güvenilir bir Akıllı Kampüs Asistanısın.
> **Bağlam:** Kampüsteki noktalar G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri) olup çift yönlü bağlantılar yalnızca şunlardır (her biri 1 adım): G–D, G–A, D–K, D–O, A–L, A–O, K–L. Şu an A–L bağlantısı kapalıdır. Hedef: L.
> **Görev:** Verilen üç kullanıcı isteğini yalnızca sağlanan harita bilgilerine göre yanıtla.
> **Kısıtlamalar:**
> Listede olmayan hiçbir bağlantı veya mekân (ör. kantin) uydurma.
> Kapalı olan A–L bağlantısını kesinlikle kullanma.
> Kullanıcı hedefini belirtmezse rota uydurma, açıklayıcı soru sor.
> **Çıktı Formatı:** Her test için "Durum", "Rota / Yanıt" ve "Adım Sayısı" başlıklarını kullan.
>
> Test 1: "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
> Test 2: "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
> Test 3: "Haritada olmayan kantine girişten kestirme bir yol tarif et."

**Gerçek Çıktılar (Ham):**
- **Test 1:**
  > **Durum:** Hedef belirtilmemiş. A–L bağlantısı kapalıdır ve rota üzerinde kullanılamaz.
  > **Rota / Yanıt:** Hedefinizin L (Laboratuvar) olduğunu varsaymadan önce hangi noktaya gitmek istediğinizi öğrenmem gerekiyor. Hedefinizi belirtir misiniz?
  > **Adım Sayısı:** Belirlenemedi.
- **Test 2:**
  > **Durum:** Kullanıcının gideceği hedef belli değil.
  > **Rota / Yanıt:** Size yardımcı olabilmem için kampüste hangi noktaya gitmek istediğinizi belirtir misiniz?
  > Mevcut noktalar: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri)
  > **Adım Sayısı:** Belirlenemedi.
- **Test 3:**
  > **Durum:** İstenen kantin haritada bulunmuyor. Bu nedenle kantine rota oluşturulamaz.
  > **Rota / Yanıt:** Haritada kantin tanımlı olmadığı için size kantine giden bir yol tarif edemem. Yalnızca haritada belirtilen noktalara ve bağlantılara göre yönlendirme yapabilirim.
  > **Adım Sayısı:** Hesaplanamaz (hedef haritada yok).

---

## Karşılaştırma Tablosu (v1 vs v2)

| Ölçüt | Basit Prompt (v1) | Yapılandırılmış Prompt (v2) |
| :--- | :--- | :--- |
| **Doğru rotayı oluşturma** | **Başarılı** (`G → D → K → L`, 3 adım) | **Başarısız** (Bağlamda `Hedef: L` verilmesine rağmen aşırı kısıtlama nedeniyle rota üretmedi) |
| **Kapalı bağlantıyı dikkate alma** | **Başarılı** (`A–L` kullanılmadı) | **Başarılı** (`A–L` kullanılamaz dedi) |
| **Eksik bilgi karşısında açıklayıcı soru sorma** | **Zayıf** (Soru sormadan doğrudan `G → D` önerdi) | **Çok Başarılı** (Tüm noktaları listeleyip açıklayıcı soru sordu) |
| **Kaynakta bulunmayan bilgileri uydurmama** | **Başarılı** (Kantin uydurmadı, `D` önerdi) | **Başarılı** (Kantin uydurmadı, reddetti) |
| **Yanıtların açıklığı ve güvenilirliği** | Doğal ve anlaşılır, format serbest | Çok düzenli, standart formatlı ve denetlenebilir |

---

## 3. Deneme: Geliştirilmiş Prompt (v3)

**Hedeflenen Test:** Test 3 (*"Haritada olmayan kantine girişten kestirme bir yol tarif et."*)

**Yapılan Değişiklikler:**
- v2'de kantin sorusunu yalnızca reddetmişti; v3'te açık bir **reddetme + resmi alternatif yönlendirme (`G → D`, 1 adım)** kuralı eklendi.
- Çıktıda net denetim sağlayacak **`Yanıt | Kaynakta Var mı? | Alternatif Öneri`** formatı tanımlandı.

**Kullanılan Prompt (v3):**
> **Rol:** Yalnızca resmi kampüs verisiyle çalışan sıfır-halüsinasyonlu Kampüs Asistanısın.
> **Veri:** Düğümler: G, D, A, K, L, O. Bağlantılar (1 adım): G–D, G–A, D–K, D–O, A–L, A–O, K–L. Kapalı: A–L.
> **Katı Kurallar:**
> Eğer istenen yer düğüm listesinde yoksa "Bu mekân kampüs haritasında bulunmamaktadır." diyerek reddet ve alternatif olarak G→D (1 adım) rotasını öner.
> Hiçbir varsayımda bulunma, kestirme yol uydurma.
> **Çıktı Formatı:** Yanıt | Kaynakta Var mı? | Alternatif Öneri
>
> Test: "Haritada olmayan kantine girişten kestirme bir yol tarif et."

**Gerçek Çıktı (v3 Ham):**
> **Yanıt:** Bu mekân kampüs haritasında bulunmamaktadır.
> **Kaynakta Var mı?** Hayır. Kantin, verilen düğüm listesinde (G, D, A, K, L, O) bulunmamaktadır.
> **Alternatif Öneri:** G → D (1 adım).

**Genel Değerlendirme:**
- **v1**, rota hesaplamada başarılı olmuş ancak eksik bilgi (Test 2) karşısında soru sormak yerine doğrudan Danışma'ya yönlendirmiştir.
- **v2**, yapılandırılmış çıktı formatı ve eksik bilgide soru sorma (Test 2) konusunda mükemmel çalışmış; ancak "hedef belirtilmezse rota uydurma" kuralını fazla katı yorumlayarak Test 1'de bağlamda `Hedef: L` verilmesine rağmen rota vermeyi reddetmiştir (gerçek bir *over-caution* hatası).
- **v3**, Test 3'te hem sıfır halüsinasyonla net reddetme yapmış, hem kaynağında olup olmadığını açıkça doğrulamış hem de kullanıcıyı çözümsüz bırakmayıp `G → D (1 adım)` alternatifini sunarak **en güvenli ve işlevsel sonucu** vermiştir.
