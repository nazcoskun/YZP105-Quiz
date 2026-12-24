
# 2. Spam Skorlarına Göre Karar Kuralları

## 2.1. Karar Eşiklerinin Belirlenmesi

Yapay zekâ sisteminin verdiği spam skorlarına göre üç farklı karar aralığı belirlenmiştir.

| Spam Skoru | Karar |
|---|---|
| %80 - %100 | Doğrudan spam klasörüne gönder |
| %50 - %79 | İnsan kontrolüne yönlendir |
| %0 - %49 | Gelen kutusunda bırak |

## 2.2. Karar Aralıklarının Açıklaması

**1. %80 - %100: Doğrudan Spam**

Spam olma ihtimali yüksek olan e-postalar bu aralıkta değerlendirilir. Bu nedenle doğrudan spam klasörüne gönderilir.

**2. %50 - %79: İnsan Kontrolü**

Sistemin kararsız kaldığı e-postalardır. Önemli bir e-postanın yanlışlıkla silinmesini veya spam klasörüne gönderilmesini önlemek için insan kontrolüne yönlendirilir.

**3. %0 - %49: Gelen Kutusu**

Spam olma ihtimali düşük olan e-postalar bu aralıkta değerlendirilir ve gelen kutusunda bırakılır.

## 2.3. Beş E-posta Üzerinde Uygulama

| E-posta | Spam Skoru | Verilen Karar |
|---|---:|---|
| A | %95 | Doğrudan spam |
| B | %72 | İnsan kontrolü |
| C | %42 | Gelen kutusu |
| D | %15 | Gelen kutusu |
| E | %83 | Doğrudan spam |

## 2.4. Kararların Değerlendirilmesi

**A E-postası (%95):** Spam skoru oldukça yüksek olduğu için doğrudan spam klasörüne gönderilir.

**B E-postası (%72):** Orta-yüksek seviyede bir skor aldığı için kesin karar vermek yerine insan kontrolüne yönlendirilir.

**C E-postası (%42):** Spam skoru %50'nin altında olduğu için gelen kutusunda bırakılır.

**D E-postası (%15):** Spam olma ihtimali düşük olduğundan gelen kutusunda bırakılır.

**E E-postası (%83):** Yüksek spam skoru nedeniyle doğrudan spam klasörüne gönderilir.

## 2.5. Eşiklerin Seçilme Nedeni

%80 eşiğinin seçilme nedeni, yalnızca spam olma ihtimali yüksek görünen e-postaların otomatik olarak spam klasörüne gönderilmesini sağlamaktır.

%50 ile %79 arasındaki aralıkta insan kontrolünün kullanılması, sistemin kararsız kaldığı durumlarda yanlış karar riskini azaltır.

%50'nin altındaki e-postalar ise düşük spam skoru nedeniyle gelen kutusunda bırakılır.

Bu eşikler örnek çalışma için tarafımızdan belirlenmiştir. Gerçek bir sistemde eşikler, test sonuçlarına ve hata maliyetlerine göre yeniden düzenlenmelidir.
