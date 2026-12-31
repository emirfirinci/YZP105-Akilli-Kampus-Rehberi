# Görev 4: Bireysel Değerlendirme

## 1. Tabela tanıma işlemi için hangi makine öğrenmesi türü kullanılabilir?
Etiketlenmiş tabela görsellerinden (G, D, A, K, L, O) sınıflandırma yapıldığı için **Gözetimli Öğrenme (Supervised Learning)** — özellikle çok sınıflı görüntü sınıflandırma (veya nesne tespiti) — kullanılır.

## 2. CNN ve aktarımlı öğrenme (Transfer Learning) bu sistemde nasıl kullanılabilir?
- **CNN (Evrişimli Sinir Ağları):** Tabelalardaki harf kenarlarını, şekillerini, ok işaretlerini ve renk kontrastlarını evrişim katmanlarıyla otomatik olarak çıkarıp sınıf olasılıklarını tahmin eder.
- **Aktarımlı Öğrenme (Transfer Learning):** Kampüs tabelası veri seti genellikle küçük olduğundan sıfırdan model eğitmek yerine ImageNet gibi büyük veri setlerinde önceden eğitilmiş bir model (ör. ResNet, MobileNet, EfficientNet) alınır ve son katmanları yalnızca kampüsümüzdeki 6 tabela sınıfı (`G, D, A, K, L, O`) için yeniden eğitilir (fine-tuning). Bu sayede çok daha az veri ve zamanla yüksek doğruluk elde edilir.

## 3. 1966 yılında geliştirilen ELIZA ile günümüzdeki büyük dil modelleri (LLM) arasındaki temel fark nedir?
- **ELIZA (1966):** Önceden elle yazılmış katı **kalıp eşleştirme (pattern matching)** ve kural tabanlı senaryolarla çalışırdı. Cümlenin anlamını kavramaz, sadece anahtar kelimeleri yakalayıp şablon cevaplar üretirdi.
- **Günümüz LLM'leri:** Milyarlarca parametreli derin sinir ağları (Transformer mimarisi) üzerinde devasa metin verileriyle eğitilir. Bağlamı, çok adımlı talimatları ve kısıtlamaları istatistiksel olarak kavrayıp dinamik, esnek ve doğal yanıtlar üretebilir.

## 4. Kampüs rehberinde hangi durumlarda kural tabanlı sistemler tercih edilebilir?
- Kesin ve değişmez güvenlik/yönlendirme kurallarında (ör. `A–L` kapalıysa kesinlikle kullanma).
- Harita dışı mekân (ör. kantin) sorgularının engellenmesinde.
- Belirsiz hedef girildiğinde kullanıcıya netleştirici soru sorulmasında.
- Yangın/acil durum gibi sıfır hata toleranslı yönlendirmelerde deterministik davranış gerektiği için kural tabanlı sistemler tercih edilmelidir.

## 5. Yapay zekânın yanlış yönlendirme yapması nasıl önlenebilir?
- LLM'nin yalnızca doğrulanmış graf/veritabanı bilgilerini kullanmasını sağlayan **RAG (Retrieval-Augmented Generation)** ve kesin **BFS rota motoru** entegre edilerek,
- Katı sistem kısıtlamaları (prompt guardrails) uygulanarak,
- Görüntü tanıma modelinde güven skoru eşiği (%80 altı insan kontrolüne yönlendirme) ve model kalibrasyonu kullanılarak,
- Kapalı bağlantıların anlık olarak harita grafından düşülmesiyle yanlış yönlendirme önlenebilir.

## 6. Kullanıcıların kişisel verilerini korumak için hangi önlemler alınmalıdır?
- **Veri Minimizasyonu:** Kamera görüntülerinde veya sorularda kişilerin yüzleri, öğrenci numaraları veya kimlik bilgileri kaydedilmemeli/anonimleştirilmelidir.
- **Açık Rıza ve Şeffaflık:** Konum veya kamera erişimi öncesi kullanıcıdan açık izin alınmalıdır.
- **Güvenli İşleme:** Mümkünse görüntü işleme cihaz üzerinde (edge/on-device) yapılmalı, sunucuya ham görüntü gönderilmemeli ve iletişim şifrelenmelidir (HTTPS/TLS).

## 7. Gerçekleştirdiğiniz deneylerde karşılaştığınız en önemli hata nedir?
- Model analizi kısmında **Örnek 2**'de modelin yanlış bir tahmine (`L` yerine `K`) **%84 gibi yüksek bir güven skoru** vermesi en kritik hatadır. Prompt deneylerinde ise kısıtlama verilmediğinde dil modelinin haritada olmayan bir mekân (kantin) veya kapalı yol hakkında varsayımda bulunma (halüsinasyon) eğilimi en önemli risk olarak gözlemlenmiştir.

## 8. Sistemin hangi durumlarda insan kontrolüne ihtiyaç duyacağını açıklayınız?
- Tabela tanıma modelinin güven skoru belirlenen eşiğin (`%80`) altında kaldığında (Örnek 4 ve Örnek 6 gibi).
- Haritada olmayan, yeni açılmış veya geçici olarak kapanmış bir alan hakkında kullanıcı sorusu geldiğinde.
- Erişilebilirlik (ör. tekerlekli sandalye/engelli rampası) veya acil durum gibi yüksek riskli yönlendirme taleplerinde sistem doğrudan bir görevliye/danışmaya devredilmelidir.
