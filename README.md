# Yapay Zekâ Destekli Web Uygulaması

## Proje Hakkında

Bu proje, yapay zekâ ve veri tabanı teknolojilerini bir web uygulamasında birleştirmeyi amaçlamaktadır.

## Projenin Amaçları

- Kullanıcı dostu bir web arayüzü geliştirmek.
- İlişkisel veri tabanı tasarlamak.
- Yapay zekâ entegrasyonu gerçekleştirmek.
- Kullanıcı verilerini güvenli bir şekilde yönetmek.

## Planlanan Özellikler

- Kullanıcı kayıt ve giriş sistemi
- Yapay zekâ destekli asistan
- Veri tabanı entegrasyonu
- Kullanıcı geçmişi
- Etkileşimli web arayüzü

## Geliştiriciler ve Görev Dağılımı

| Alan | Geliştiriciler |
|---|---|
| Veri Tabanı (Database) | Arvin Dehghan, Altan Subaşı |
| Backend | Arvin Dehghan |
| Frontend | Altan Subaşı |

## Veri Tabanı Tasarımı

- ER (Varlık-İlişki) diyagramı
- Veri tabanı şeması
- Tablolar ve ilişkiler
- Birincil ve yabancı anahtarlar
- SQL sorguları

## Kullanılacak Teknolojiler

Kullanılacak teknolojiler proje geliştirme sürecinde belirlenecektir.


## Veritabanı Dersi Proje Ödevi — 25 Aralık 2026

Bu aşamada kullanıcı, sohbet ve mesaj tabloları oluşturulmuş, örnek veriler eklenmiş ve kümeleme sorguları hazırlanmıştır.

| Dosya | Açıklama |
|---|---|
| [schema.sql](schema.sql) | Tablolar ve ilişkiler |
| [insert.sql](insert.sql) | Örnek veri ekleme sorguları |
| [aggregation.sql](aggregation.sql) | COUNT, AVG, SUM, MIN, MAX, GROUP BY, HAVING |
| [ER-diagram.md](ER-diagram.md) | Varlık-ilişki diyagramı |

### Çalıştırma

Boş bir SQL veritabanında sırasıyla schema.sql, insert.sql ve aggregation.sql dosyalarını çalıştırın. SQLite kullanılıyorsa yabancı anahtar denetimi için önce `PRAGMA foreign_keys = ON;` komutunu çalıştırın.

### Test sonuçları

SQLite üzerinde test edilmiştir: 3 kullanıcı, 4 sohbet, 5 mesaj. Ortalama mesaj uzunluğu 16.6, toplam 83, minimum 10, maksimum 31 karakterdir. Kullanıcı başına sohbet sayıları 2, 1, 1 olarak bulunmuştur. Birden fazla sohbeti olan kullanıcı ID'si 1'dir. Yabancı anahtar ihlali bulunmamıştır.

Bu teslim veritabanı aşamasını kapsamaktadır; web arayüzü ve yapay zekâ entegrasyonu henüz uygulanmamıştır.

GitHub: https://github.com/Arvinvx/Yapay-Zek-Destekli-Web-Uygulamas-

## Bağlantılı Veritabanı Projesi

Veritabanı bileşeninin ayrı deposu: [dbms](https://github.com/Arvinvx/dbms). SQL dosyaları bu depoda da bulunmaktadır. Web uygulamasıyla çalışma zamanı bağlantısı henüz geliştirilmemiştir.
