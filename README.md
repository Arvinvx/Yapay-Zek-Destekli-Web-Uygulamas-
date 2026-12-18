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


## Veritabanı Bileşeni

SQL dosyaları ve ER diyagramı [dbms](https://github.com/Arvinvx/dbms) deposunda tutulmaktadır. Bu depo `database/` dizinine Git submodule olarak bağlanmıştır.

```bash
git clone --recurse-submodules https://github.com/Arvinvx/Yapay-Zek-Destekli-Web-Uygulamas-.git
```

Mevcut klonlarda: `git submodule update --init --recursive`.

Veritabanı kurulum talimatları database/README.md dosyasındadır. Web uygulamasının çalışma zamanı bağlantısı henüz geliştirilmemiştir.
