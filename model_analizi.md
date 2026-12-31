# Görev 2: Tabela Tanıma Modeli Analizi

## 1. Test Sonuçlarının Değerlendirilmesi

| Örnek | Gerçek Sınıf | Tahmin | Güven Skoru | Sonuç | %80 Eşiği Kararı |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | K | K | %93 | Doğru | Otomatik Kabul |
| 2 | L | K | %84 | **Yanlış** | **Otomatik Kabul (Riskli!)** |
| 3 | O | O | %92 | Doğru | Otomatik Kabul |
| 4 | K | L | %55 | Yanlış | İnsan Kontrolü |
| 5 | L | L | %95 | Doğru | Otomatik Kabul |
| 6 | O | K | %52 | Yanlış | İnsan Kontrolü |

- **Doğru Tahminler:** Örnek 1, Örnek 3, Örnek 5 (Toplam **3 adet**)
- **Yanlış Tahminler:** Örnek 2, Örnek 4, Örnek 6 (Toplam **3 adet**)

---

## 2. Doğruluk Oranı (Accuracy) Hesaplaması
$$\text{Accuracy} = \frac{\text{Doğru Tahmin Sayısı}}{\text{Toplam Örnek Sayısı}} = \frac{3}{6} = 0.50 \quad (\%50)$$

---

## 3. Hedef Sınıf L (Laboratuvar) İçin Precision Hesaplaması
Hedef sınıfımız **L** (TEK grup) için:
- **True Positive (TP):** Gerçek sınıfı **L** olup modelin **L** tahmin ettiği örnekler → Örnek 5 (**TP = 1**)
- **False Positive (FP):** Gerçek sınıfı **L olmadığı hâlde** modelin **L** tahmin ettiği örnekler → Örnek 4 (Gerçek: K, Tahmin: L) (**FP = 1**)

$$\text{Precision}_L = \frac{TP}{TP + FP} = \frac{1}{1 + 1} = \frac{1}{2} = 0.50 \quad (\%50)$$

*(Yorum: Model "Bu tabela Laboratuvar (L)" dediğinde bunun yalnızca %50'si gerçekten doğrudur.)*

---

## 4. İnsan Kontrolüne Gönderilecek Örnekler (%80 Güven Eşiği)
Güven skoru `%80` altında olan tahminler insan kontrolüne gönderilir:
- **Örnek 4:** Güven skoru `%55` (< %80) → **İnsan kontrolüne gönderilir.**
- **Örnek 6:** Güven skoru `%52` (< %80) → **İnsan kontrolüne gönderilir.**

*(Diğer örnekler olan 1, 2, 3 ve 5; %80 ve üzerinde olduğu için otomatik kabul edilir.)*

---

## 5. Yüksek Güven Skoruna Rağmen Yanlış Tahmin Yapılan Örnek
- **Örnek 2:** Gerçek sınıf **L** iken model **K** tahmini yapmış ve bu yanlış tahmine **%84** gibi yüksek bir güven skoru vermiştir.

### Yüksek Güven Skoru Neden Her Zaman Doğru Sonuç Anlamına Gelmez?
1. **Aşırı Güven (Overconfidence) ve Kalibrasyon Eksikliği:** Derin öğrenme modelleri (özellikle softmax çıkışı kullananlar), eğitim verisinde az temsil edilen veya birbirine benzeyen sınıflar arasında yanlış tahminde bulunurken bile yüksek olasılık üretebilir.
2. **Görsel Benzerlik ve Çevresel Faktörler:** Kampüsteki `K` ve `L` tabelalarının yazı tipi, rengi veya ışık/yansıma/bulanıklık koşulları modelin yanlış özellikleri (ör. sadece arka plan rengini) aşırı vurgulamasına neden olabilir.
3. **Veri Dağılımı Farkı (Domain Shift):** Test anındaki açı, mesafe veya aydınlatma eğitim verisinden farklıysa model "eminmiş gibi" yanlış karar verebilir.
