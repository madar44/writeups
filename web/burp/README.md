# Burp Intruder ile Brute Force

**Tarih:** 2026-12-10
**Ortam:** Siber Vatan lab makinesi (izinli, yerel)
**Araç:** Burp Suite Community

## Ne yaptım

Giriş formundaki parolayı Intruder ile kaba kuvvetle denedim. Amaç, giriş ucunda deneme sınırı olmadığını göstermek.

## Adımlar

1. Burp'ü uygulama menüsünden açtım. Kurulum apt ile olmadı, lab makinesinde internet yok.
2. Tarayıcı sandbox hatası verdi. *Settings > Burp's browser* altından sandbox'suz çalıştırma seçeneğiyle çözdüm.
3. Giriş isteğini Proxy'de yakalayıp Intruder'a gönderdim.
4. Saldırı tipini **Sniper** seçtim, sadece parola alanını işaretledim.
5. Payload olarak wordlist'i yükledim.
6. Sonuçları Status code ve Length sütunlarına göre sıraladım. Uzunluğu farklı olan yanıt, denemenin başarılı olabileceğini gösterdi.

## Takıldığım yer

Intruder'a gönderdiğim istekte kullanıcı adı alanı, soruda verilen `admin` olmalıydı. İlk başta bunu gözden kaçırdım. Ayrıca sonuç penceresinde düzenleme yapılamıyor, değişikliği ana Intruder sekmesinde yapmak gerekiyor.

## Ne öğrendim

- Sonuçları tek bir sütuna göre değil, birkaç sütuna göre sıralamak farkı hızlı görmemi sağladı.
- Bir isteğin hangi parametrelerinin değiştiğini önce netleştirmek, yanlış hedefe saldırmayı önlüyor.

## Savunma

- Başarısız denemelerde hesap kilitleme veya artan gecikme uygulanmalı (CWE-307).
- IP ve hesap bazında deneme sınırı konmalı.
- Çok faktörlü doğrulama açılmalı.

## Tespit

- Uygulama loglarında kısa sürede çok sayıda başarısız giriş.
- Aynı hesaba art arda farklı parolalarla gelen istekler.
