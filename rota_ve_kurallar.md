# Görev 1: Rota Belirleme ve Karar Kuralları

## Senaryo Özeti (Grup: TEK)
- **Başlangıç:** Giriş (G)
- **Hedef:** Laboratuvar (L)
- **Kapalı Bağlantı:** A – L
- **Mevcut Çift Yönlü Bağlantılar (Maliyet = 1 adım):**
  `G – D`, `G – A`, `D – K`, `D – O`, `A – L`, `A – O`, `K – L`

---

## 1. En Kısa Rota (Tüm Bağlantılar Açıkken)
- **Rota:** `G → A → L`
- **Adım Sayısı:** **2 adım** (`G–A` ve `A–L`)
- **Açıklama:** Girişten Asansör'e, Asansör'den doğrudan Laboratuvar'a geçilerek en kısa yoldan ulaşılır.

## 2. Alternatif En Kısa Rota (A – L Bağlantısı Kapalıyken)
`A – L` bağlantısı kapalı olduğunda Laboratuvar'a (`L`) yalnızca `K – L` bağlantısı üzerinden ulaşılabilir. `K`'ya ulaşan en kısa yol ise `G → D → K`'dır.
- **Rota:** `G → D → K → L`
- **Adım Sayısı:** **3 adım** (`G–D`, `D–K` ve `K–L`)
- **Not:** `G → A → O → D → K → L` (5 adım) gibi başka yollar da mevcuttur ancak en kısa alternatif rota **3 adım** ile `G → D → K → L`'dir.

---

## 3. BFS ve DFS Algoritmalarının Karşılaştırılması

| Ölçüt | BFS (Genişlik Öncelikli Arama) | DFS (Derinlik Öncelikli Arama) |
| :--- | :--- | :--- |
| **Arama Stratejisi** | Başlangıçtan itibaren komşuları katman katman (seviye seviye) tarar. | Bir dal boyunca gidebildiği en derin noktaya kadar iner, sonra geri döner. |
| **Veri Yapısı** | Kuyruk (Queue - FIFO) | Yığın (Stack - LIFO) |
| **En Kısa Yol Garantisi** | Tüm kenar maliyetleri eşit (1 adım) olduğunda **her zaman en kısa yolu garanti eder**. | En kısa yolu **garanti etmez**; ilk bulduğu derin yolu döndürebilir. |
| **Bellek Kullanımı** | Geniş graflarda daha fazla bellek kullanabilir. | Daha az bellek kullanır. |

**Bu Problem İçin Hangisi Daha Uygundur?**
Bu kampüs rehberi problemi için **BFS (Breadth-First Search)** algoritması daha uygundur. Çünkü tüm bağlantılar arasındaki maliyet eşit (1 adım) olarak tanımlanmıştır. BFS, başlangıç noktasından (G) katman katman ilerlediği için hedefe (L) ulaştığı ilk anda **kesin olarak en kısa rotayı** (açıkken 2 adım, kapalıyken 3 adım) garanti eder. DFS ise ilk dalda örneğin `G → A → O → D → K → L` (5 adım) gibi daha uzun bir rota döndürme riski taşır.

---

## 4. IF–THEN Karar Kuralları

### Kural 1: Bağlantının Kapalı Olması
- **Kural:**
  `IF` rota üzerindeki bir bağlantı `(X – Y)` kapalı durumdaysa `THEN` bu bağlantıyı arama grafından çıkar, kalan açık bağlantılarla BFS çalıştırarak hedefe en kısa alternatif rotayı öner ve kullanıcıya kapalı bağlantıyı bildir.
- **Senaryomuzda Çalışması:**
  Kullanıcı `G`'den `L`'ye gitmek istediğinde normalde `G → A → L` rotası seçilmelidir. Ancak `A – L` bağlantısı kapalı olduğundan sistem bu kenarı devre dışı bırakır, kalan bağlantılar üzerinde yeniden en kısa yol araması yapar ve kullanıcıya *"A – L bağlantısı kapalıdır. Alternatif en kısa rota: G → D → K → L (3 adım)"* yanıtını üretir.

### Kural 2: Kullanıcının Hedef Bilgisini Belirtmemesi
- **Kural:**
  `IF` kullanıcının isteğinde hedef düğüm (`K`, `L`, `O`, `D`, `A`) belirtilmemişse veya belirsizse `THEN` rota oluşturma işlemini durdur, kullanıcıya kampüste ulaşılabilir noktaları listeleyerek netleştirici bir soru sor.
- **Senaryomuzda Çalışması:**
  Kullanıcı *"Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."* dediğinde sistem rastgele bir rota (ör. `L` veya `K`) uydurmak yerine *"Nereye gitmek istiyorsunuz? Kampüsteki noktalar: Danışma (D), Asansör (A), Kütüphane (K), Laboratuvar (L), Öğrenci İşleri (O). İsterseniz önce Danışma (D)'ye yönlendirebilirim."* şeklinde açıklayıcı bir yanıt verir.
