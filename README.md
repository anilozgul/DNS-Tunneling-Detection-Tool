# Machine Learning Based DNS Tunneling Detection Tool 

**Author:** Anıl Özgül  
**Project Type:** B2280.010015 - Graduation Project / Academic Research

---

## 📝 Abstract (Özet)
Bu çalışmada, DNS trafiği üzerinden gerçekleştirilen veri sızdırma (**DNS tunneling**) saldırılarının makine öğrenmesi yöntemleri ile tespit edilmesi amaçlanmıştır. Çalışmada *feature-engineered* DNS veri seti kullanılarak **Decision Tree**, **Random Forest**, **Extra Trees** ve **Gradient Boosting** algoritmaları karşılaştırılmıştır. Veri setindeki sınıf dengesizliği (imbalance) problemi **SMOTE** yöntemi ile giderilmiştir. Yapılan deneyler sonucunda **Extra Trees** algoritmasının **%97 doğruluk (accuracy)** ile en yüksek performansı gösterdiği gözlemlenmiştir[cite: 1]. Ayrıca geliştirilen model kullanılarak yeni DNS verileri üzerinde tahmin yapabilen basit bir analiz aracı (CLI / Script) oluşturulmuştur[cite: 1].

---

## 1. Introduction (Giriş)
Dijital dönüşümün hızlanmasıyla birlikte siber tehdit yüzeyi katlanarak artmıştır[cite: 1]. Kurumsal ağların kalbi olan **Active Directory** merkezi yönetim kolaylığı sağlarken; yetkilendirme hataları ve zayıf parolalar nedeniyle saldırganların birincil hedefi haline gelmektedir[cite: 1].

Ağ altyapısının temel taşı olan **Domain Name System (DNS)**, internet trafiğinde genellikle filtrelenmeyen ve sıkça suistimal edilen bir protokoldür[cite: 1]. Saldırganlar, klasik kural tabanlı güvenlik çözümlerini (IDS/IPS/Güvenlik Duvarı) atlatmak için **DNS Tunneling** yöntemini kullanarak veri sızdırmakta veya Komuta Kontrol (C2) sunucuları ile iletişim kurmaktadır[cite: 1]. 

Klasik sistemlerin yetersiz kaldığı bu noktada, büyük veri kümeleri içindeki anormal davranışları tespit edebilen **Makine Öğrenmesi (Machine Learning)** yöntemleri devreye girmektedir[cite: 1]. Bu çalışmanın amacı, DNS trafiği üzerinden anomali tespiti gerçekleştirmek ve makine öğrenmesi modellerinin etkinliğini kanıtlamaktır[cite: 1].

![Global Cyber Threat Map](<img width="1610" height="912" alt="Image" src="https://github.com/user-attachments/assets/afcd87b6-f13b-4499-8fff-d83a5d9b8460" />)[cite: 1]

---

## 2. Methodology (Metodoloji)
Proje mimarisi ve veri işleme hattı (pipeline) 5 ana bölümden oluşmaktadır[cite: 1]:
1. Veri Toplama (Data Collection)[cite: 1]
2. Veri Temizleme & Ön İşleme (Data Cleaning & Preprocessing)[cite: 1]
3. Özellik ve Hedef Değişken Ayrımı (X / y Split)[cite: 1]
4. Sınıf Dengeleme (SMOTE)[cite: 1]
5. Model Eğitimi ve Analiz[cite: 1]

### 2.1 Veri Toplama
* Veri seti, siber güvenlik dünyasında "Altın Standart" kabul edilen **CIC (Kanada Siber Güvenlik Enstitüsü)** üzerinden temin edilmiştir[cite: 1]. CIC veri setleri, gerçek dünya internet trafiğindeki gecikmeleri ve paket kayıplarını birebir yansıtmaktadır[cite: 1].
* Ağır ve hafif atak girişimleri ile normal (*benign*) trafik verileri Google Colab ortamına aktarılmıştır[cite: 1].

### 2.2 Veri Temizleme & Ön İşleme
* Veri setinde bulunan `distinct_ns` ve `distinct_ip` gibi metinsel (*string*) ifadeler, modelde *overfitting* (aşırı öğrenme) riski yaratabileceği ve makine öğrenmesi modelleri tarafından doğrudan okunamayacağı için temizlenmiştir[cite: 1].
* Atak verilerine `label = 1`, normal verilere `label = 0` etiketi verilerek veri setleri birleştirilmiştir (`pd.concat`)[cite: 1].
* `dropna()` ve `drop_duplicates()` fonksiyonları kullanılarak eksik ve yinelenen veriler ayıklanmıştır[cite: 1].

### 2.3 Sınıf Dengeleme (SMOTE)
İlk veri birleştirmede veri setinin **%99'unun normal, %1'inin atak** verisi olduğu (16239 Normal / 95 Atak) tespit edilmiştir[cite: 1]. Bu dengesizlik modelin ezber yapmasına yol açacağı için **SMOTE (Synthetic Minority Over-sampling Technique)** kullanılmıştır[cite: 1]. SMOTE, azınlıkta olan atak verilerinden sentetik ve mantıksal yeni veriler üreterek sınıf dengesini (16239 / 16239) sağlamıştır[cite: 1].

![SMOTE Dağılım Çıktısı](<img width="733" height="328" alt="Image" src="https://github.com/user-attachments/assets/11dcb0e9-f580-4df5-8959-af5bc98db651" />)[cite: 1]

---

## 3. Model Evaluation & Benchmarks (Modellerin Karşılaştırılması)

Veri setinin %20'si test, %80'i eğitim verisi olarak ayrılmış ve modeller test edilmiştir[cite: 1].

### A. Decision Tree
* **Precision (Atak):** %96[cite: 1]
* **Recall (Atak):** %95[cite: 1]
* **F1-Score:** %96[cite: 1]

### B. Random Forest
* **Precision (Normal):** %93[cite: 1]
* **Recall (Normal):** %98[cite: 1]
* **F1-Score:** %95[cite: 1]

### C. Extra Trees (Seçilen Model) 
Extra Trees algoritması, siber güvenlikte en kritik metrik olan **Recall (Yakalama Oranı) seviyesini %98** gibi çok yüksek bir orana ulaştırmış ve en kararlı model olmuştur[cite: 1]. Overfitting riskini azaltan rastgele yapısı sayesinde bu projede ana motor olarak seçilmiştir[cite: 1].

---

## 4. Feature Importance (Öne Çıkan Değişkenler)
`matplotlib` kullanılarak yapılan analizde, modelin karar verirken en çok hangi özelliklere baktığı listelenmiştir[cite: 1]:

1. **rr_name_entropy:** Domain içindeki karakterlerin rastgelelik oranı (Saldırı domainleri daha kaotiktir)[cite: 1].
2. **rr_name_length:** Domain uzunluğu[cite: 1].
3. **ttl_variance:** DNS TTL (Time-to-Live) değerindeki düzensizlik düzeyi[cite: 1].

![Feature Importance](<img width="733" height="328" alt="Image" src="https://github.com/user-attachments/assets/11dcb0e9-f580-4df5-8959-af5bc98db651" />)[cite: 1]

---

## 5. DNS Analiz Aracı Prototipi (The Analysis Tool)
Seçilen **Extra Trees** modeli `joblib` ile paketlenmiş (`dns_extra_trees_model.pkl`) ve yeni gelen ham CSV dosyalarını tarayıp saniyeler içinde zafiyet analizi yapan dinamik bir Python betiği kodlanmıştır[cite: 1].

Araç, yeni gelen verideki eksik sütunları otomatik tespit edip `0` ile doldurma (Imputation) yeteneğine sahiptir ve çıktı olarak insan dostu bir rapor üretmektedir[cite: 1].

```python
# Analiz Aracını Çalıştırma Fonksiyonu
predict_dns_csv_clean("stateful_features_light_text.csv", "dns_predictions_clean.csv")
