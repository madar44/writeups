PortSwigger Lab: Exploiting vulnerabilities in LLM APIs

Seviye: Practitioner
Hedef: Carlos'un home dizinindeki morale.txt dosyasını silmek

Özet

Lab, LLM'in çağırabildiği API'lerden birinde OS command injection açığı içeriyor. Model kullanıcıdan gelen girdiyi API'ye iletiyor, API de bu girdiyi shell komutunun içine koyuyor. Yani modeli araya koyarak sunucuda komut çalıştırmak mümkün.

Yüzey haritalama

LLM'e hangi API'lere erişebildiğini sorarak saldırı yüzeyini çıkardım. Serbest metin alan [API adı] fonksiyonu dikkat çekiciydi.

Açık ve exploit

[API adı] fonksiyonunun parametresi shell komutuna doğrudan ekleniyor. Girdiye komut ayracı veya command substitution eklenince API'nin normal işi yapılırken komut da çalışıyor.

Kullanılan girdi: [payload]

Bu girdiyle işlemi yaptırdıktan sonra morale.txt silindi ve lab çözüldü.

Öğrendiklerim

LLM'in girdisini filtrelemeden arka plandaki API'ye geçirmek, modelin yetkisini doğrudan sisteme taşıyor. Model katmanındaki güvenlik, arkadaki API'lerin güvenliğinin yerini tutmuyor. Girdi doğrulama ve parametreli çağrı şart.
