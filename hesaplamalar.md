
# 1. Spam E-posta Tespit Sistemi ve Olasılık Hesaplamaları

## 1.1. Sistemin Amacı

Bu yapay zekâ sisteminin amacı, üniversiteye gelen e-postaları analiz ederek istenmeyen (spam) e-postaları tespit etmek ve normal e-postalardan ayırmaktır.

Sistem, e-postaların içeriklerini ve özelliklerini değerlendirerek spam olma ihtimalini belirler. Böylece kullanıcıların gereksiz, reklam amaçlı veya zararlı e-postalarla karşılaşma ihtimali azaltılmaya çalışılır.

## 1.2. Sistemin Girdileri ve Çıktıları

**Girdiler:**
- E-posta başlığı
- E-posta metni
- Gönderenin e-posta adresi
- E-postadaki bağlantılar
- Şüpheli kelimeler ve ifadeler
- Ek dosyalar

**Çıktılar:**
- Spam olarak sınıflandırma
- Normal e-posta olarak sınıflandırma
- Spam güven skoru

## 1.3. Sistemin Hatalı Kararları

Sistemin iki temel hata türü bulunmaktadır.

**Yanlış Pozitif (False Positive):**

Normal bir e-postanın yanlışlıkla spam olarak işaretlenmesidir. Örneğin, öğretim elemanının gönderdiği önemli bir duyurunun spam klasörüne düşmesi.

Tabloda bu hata sayısı 16'dır.

**Yanlış Negatif (False Negative):**

Gerçek bir spam e-postanın normal e-posta olarak değerlendirilmesidir. Örneğin, zararlı bağlantı içeren bir e-postanın gelen kutusuna bırakılması.

Tabloda bu hata sayısı 10'dur.

## 1.4. Olasılık Hesaplamaları

Verilen veriler:

- Toplam e-posta: 200
- Gerçek spam: 40
- Normal e-posta: 160
- Doğru spam tespiti: 30
- Yanlış spam tespiti: 16
- Kaçırılan spam: 10
- Doğru normal tespiti: 144

### Soru 1: Rastgele seçilen bir e-postanın spam olma olasılığı

Formül:

P(Spam) = Gerçek spam sayısı / Toplam e-posta sayısı

İşlem:

P(Spam) = 40 / 200

P(Spam) = 0,20

Sonuç: %20

### Soru 2: Gerçek bir spam e-postanın sistem tarafından spam olarak işaretlenme olasılığı

Formül:

P(Spam olarak işaretlenme | Gerçek spam) = Doğru spam tespiti / Gerçek spam sayısı

İşlem:

P = 30 / 40

P = 0,75

Sonuç: %75

### Soru 3: Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı

Formül:

P(Spam olarak işaretlenme | Normal) = Yanlış pozitif sayısı / Normal e-posta sayısı

İşlem:

P = 16 / 160

P = 0,10

Sonuç: %10

### Soru 4: Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı

Formül:

P(Gerçek spam | Spam olarak işaretlenmiş) = Doğru spam tespiti / Spam olarak işaretlenen toplam e-posta

İşlem:

P = 30 / 46

P = 0,6522

Sonuç: Yaklaşık %65,22

## 1.5. Genel Değerlendirme

Hesaplamalara göre sistem gerçek spam e-postaların %75'ini tespit edebilmektedir. Ancak normal e-postaların %10'unu yanlışlıkla spam olarak işaretlemektedir.

Spam olarak işaretlenen e-postaların yalnızca yaklaşık %65,22'sinin gerçekten spam olması, sistemin hatalı sınıflandırma yapabildiğini göstermektedir.

Bu nedenle sistemin sonuçlarının düzenli olarak değerlendirilmesi ve gerektiğinde insan kontrolünden geçirilmesi önemlidir.
