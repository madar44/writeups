# Write-up: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

* **Platform:** PortSwigger Web Security Academy
* **Zafiyet:** SQL Injection (SQLi) in `WHERE` clause
* **Seviye:** Apprentice
* **Durum:** Solved

---

## 1. Keşif (Reconnaissance)
Uygulama bir e-ticaret sitesidir ve ürünleri kategoriye göre filtrelemektedir. Kategori seçildiğinde tarayıcı `/filter?category=...` yapısında bir istek gönderir ve uygulama bu parametreyi veritabanı sorgusuna dahil eder.

Arka plandaki sorgu yapısı muhtemelen şu şekildedir:
```sql
SELECT * FROM products WHERE category = '<kategori>' AND released = 1
```
Buradaki `released = 1` koşulu, yayında olmayan (gizli) ürünleri gizlemek için kullanılır.

---

## 2. Zafiyet Analizi & Sömürme (Exploitation)
`category` parametresi sorguya doğrudan birleştirildiği için (**string concatenation**) **SQL injection** zafiyeti bulunmaktadır.

Önce `Lifestyle'--` ile tek kategori içindeki gizli ürünler kontrol edildi; ardından tüm kategorilerdeki gizli ürünleri getirmek için boolean koşulu ve yorum satırı birlikte kullanıldı:
```text
Lifestyle'+OR+1=1--
```

Bu girdi sorguya yerleştiğinde sorgu şu hale gelir:
```sql
SELECT * FROM products WHERE category = 'Lifestyle' OR 1=1--' AND released = 1
```

* `'` mevcut string değerini kapatır.
* `OR 1=1` koşulu her zaman doğru (**true**) döndüğü için tüm kayıtları eşleştirir.
* `--` yorum satırı işareti, sonrasındaki `' AND released = 1` kısıtlamasını devre dışı bırakır.

Böylece yayınlanmamış (`released = 0`) tüm ürünler listelenir ve lab tamamlanır.

---

## 3. Etki (Impact) & Çözüm (Remediation)

### Etki
Saldırgan, normalde gizli veya erişim yetkisi olmayan kayıtları görüntüleyebilir. Aynı girdi noktası `UPDATE` veya `DELETE` gibi sorgularda da kullanılıyorsa veri bozulması veya kaybı riski doğar.

### Çözüm
Kullanıcı girdisi sorgu metnine doğrudan eklenmek yerine **parameterized queries** (**prepared statements**) kullanılmalıdır:
```java
PreparedStatement statement = connection.prepareStatement(
    "SELECT * FROM products WHERE category = ? AND released = 1"
);
statement.setString(1, category);
ResultSet resultSet = statement.executeQuery();
```
