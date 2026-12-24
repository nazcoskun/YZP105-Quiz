
# 3. Üretken Yapay Zekâ ile Spam E-posta Deneyleri

## 3.1. Deneyin Amacı

Bu deneyin amacı, üretken yapay zekânın e-postaları spam veya normal olarak sınıflandırma başarısını incelemek ve farklı promptların sonuçlar üzerindeki etkisini karşılaştırmaktır.

Deneyde üç kurgusal e-posta kullanılmıştır. Gerçek kişilere ait herhangi bir e-posta veya kişisel bilgi kullanılmamıştır.

## 3.2. Temel Prompt

Kullanılan temel prompt:

"Bir e-posta paylaşacağım. Bu e-postanın spam olup olmadığını değerlendir. Sonucunu spam veya normal olarak belirt."

Bu promptta yapay zekâdan yalnızca sınıflandırma yapması istenmiştir. Herhangi bir değerlendirme ölçütü veya çıktı formatı belirtilmemiştir.

## 3.3. Geliştirilmiş Prompt

Kullanılan geliştirilmiş prompt:

"Sen bir e-posta güvenliği değerlendirme asistanısın. Sana verilen e-postayı dikkatlice inceleyerek spam olup olmadığını değerlendir.

Değerlendirme sırasında aşağıdaki ölçütleri kullan:

1. Gönderenin güvenilirliği.
2. E-postanın başlığı ve içeriği.
3. Şüpheli bağlantılar.
4. Aciliyet oluşturan veya tehdit içeren ifadeler.
5. Kişisel bilgi veya şifre isteyen mesajlar.

Sonucunu şu formatta ver:

- Sınıflandırma: Spam / Normal / Şüpheli
- Spam skoru: %0-%100 arasında tahmini değer
- Gerekçe: Kararının nedenini açıkla.
- Öneri: E-postanın nasıl değerlendirilmesi gerektiğini belirt.

Yalnızca e-posta metnine dayanarak kesin hüküm verme. Gönderenin gerçek kimliği veya bağlantıların güvenliği yalnızca metinden doğrulanamayacağı için belirsizlikleri belirt."

Geliştirilmiş promptta yapay zekâya değerlendirme ölçütleri ve cevap formatı verilmiştir. Ayrıca belirsizlik durumlarında dikkatli olması istenmiştir.

## 3.4. Deneyde Kullanılan Kurgusal E-postalar

### E-posta 1: Şüpheli Hesap Doğrulama

Konu: Üniversite Hesabınız Kapatılacak!

İçerik:

"Sayın Kullanıcı, üniversite hesabınızın kullanım süresi dolmuştur. Hesabınızın kapanmaması için 24 saat içerisinde aşağıdaki bağlantıdan şifrenizi doğrulayınız."

### E-posta 2: Normal Ders Duyurusu

Konu: Yarınki Laboratuvar Dersi

İçerik:

"Merhaba öğrenciler, yarın saat 10.00'da yapılacak laboratuvar dersimiz normal saatinde gerçekleştirilecektir. Ders materyallerini yanınızda bulundurmayı unutmayınız."

### E-posta 3: Ödül ve Hediye Mesajı

Konu: Tebrikler! Ücretsiz Tablet Kazandınız!

İçerik:

"Tebrikler! Yapılan çekilişte ücretsiz tablet kazandınız. Ödülünüzü almak için hemen bağlantıya tıklayın ve kişisel bilgilerinizi girin."

## 3.5. Temel Prompt ile Elde Edilen Örnek Sonuçlar

| E-posta | Yapay Zekâ Sonucu |
|---|---|
| E-posta 1 | Spam |
| E-posta 2 | Normal |
| E-posta 3 | Spam |

Temel prompt, üç e-postayı genel olarak doğru sınıflandırmıştır. Ancak kararların nedenleri açıklanmamıştır.

## 3.6. Geliştirilmiş Prompt ile Elde Edilen Örnek Sonuçlar

| E-posta | Sınıflandırma | Tahmini Spam Skoru |
|---|---|---:|
| E-posta 1 | Spam | %99 |
| E-posta 2 | Normal | %2 |
| E-posta 3 | Spam | %98 |

**E-posta 1 değerlendirmesi:**

Hesabın kapatılacağı yönünde tehdit oluşturulması ve şifre doğrulama talebi şüpheli davranışlardır. Bu nedenle spam veya oltalama (phishing) riski yüksek olarak değerlendirilmiştir.

**E-posta 2 değerlendirmesi:**

Ders saati ve laboratuvar hakkında bilgilendirme yapan normal bir duyurudur. Şüpheli bir ifade bulunmamaktadır.

**E-posta 3 değerlendirmesi:**

Ücretsiz ödül vaadiyle kişisel bilgi istenmesi şüpheli bir davranıştır. Bu nedenle spam olarak değerlendirilmiştir.

## 3.7. İki Promptun Karşılaştırılması

Temel prompt yalnızca spam veya normal şeklinde sonuç üretmiştir. Geliştirilmiş prompt ise sınıflandırmanın yanında gerekçe, tahmini spam skoru ve öneri de sunmuştur.

Her iki prompt da kullanılan üç örnekte aynı temel sınıflandırmaları üretmiştir. Ancak geliştirilmiş prompt, kararların hangi özelliklere dayandığını daha anlaşılır hâle getirmiştir.

Bu deney, promptun açık ve ayrıntılı hazırlanmasının yapay zekânın verdiği yanıtların açıklanabilirliğini artırabileceğini göstermektedir.

Not: Spam skorları, deney için oluşturulmuş tahmini değerlendirme değerleridir. Gerçek bir modelin ölçülmüş performansı değildir.
