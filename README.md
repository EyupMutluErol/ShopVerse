# ShopVerse - Profesyonel E-Ticaret Projesi

Shopverse, .NET 9 kullanılarak geliştirilmiş, gerçek hayat senaryolarını simüle eden, Çok Katmanlı (N-Layer) mimariye sahip kapsamlı bir E-Ticaret projesidir.

Bu proje; Clean Code prensipleri, SOLID standartları ve modern yazılım geliştirme pratiklerine uygun olarak, ölçeklenebilir ve kurumsal bir mimariyle tasarlanmıştır.

## Mimari Yapı

Proje, sorumlulukların ayrılması (Separation of Concerns), sürdürülebilirlik ve test edilebilirlik için **N-Layer Architecture (Çok Katmanlı Mimari)** yapısında kurgulanmıştır:

* **ShopVerse.Entities:** Veritabanı tabloları, varlıklar (Entities) ve temel modeller.
* **ShopVerse.DataAccess:** Veritabanı bağlamı (EF Core Context), migration işlemleri ve Generic Repository deseninin uygulandığı katman.
* **ShopVerse.Business:** İş kuralları, validasyonlar (FluentValidation) ve veri transfer objeleri (DTO).
* **ShopVerse.WebUI:** Müşteriler ve yönetim paneli için geliştirilen ASP.NET Core MVC arayüzü.
* **ShopVerse.WebAPI:** Dış servisler ve farklı platformlar için veri sağlayan RESTful API katmanı.

## Teknolojiler ve Araçlar

* **Framework:** .NET 9.0
* **Veritabanı:** MS SQL Server
* **ORM:** Entity Framework Core (Code First Yaklaşımı)
* **Kimlik Doğrulama:** ASP.NET Core Identity
* **Doğrulama:** FluentValidation
* **Frontend:** ASP.NET Core MVC, Bootstrap 5, HTML5/CSS3
* **Versiyon Kontrol:** Git

## Temel Özellikler

* **Gelişmiş Kategori Yönetimi:** İç içe sınırsız alt kategori yapısı (Örn: Elektronik -> Bilgisayar -> Dizüstü -> Gaming).
* **Generic Repository Pattern:** Merkezi ve tekrar kullanılabilir veri erişim katmanı.
* **Yönetim Paneli (Admin Dashboard):** Ürün, kategori, sipariş ve kullanıcı yönetimi için tam kontrol.
* **Sepet ve Sipariş Süreci:** Oturum bazlı sepet yönetimi ve sipariş aşamaları.
* **Ödeme Simülasyonu:** SOLID prensiplerine uygun, geliştirilebilir sahte banka servisi entegrasyonu.
* **Web API Entegrasyonu:** Verilere dışarıdan erişim sağlayan API uç noktaları.

## Proje Klasör Yapısı

* ShopVerse.Business
* ShopVerse.DataAccess
* ShopVerse.Entities
* ShopVerse.WebAPI
* ShopVerse.WebUI

##  Lisans ve Telif Hakkı

**© 2025 [Eyüp Mutlu Erol] - Tüm Hakları Saklıdır.**

Bu proje, sertifikasyon ve eğitim süreci kapsamında şahsi olarak geliştirilmiştir. Projenin kaynak kodlarının, tasarımının veya içeriğinin sahibinin yazılı izni olmaksızın kopyalanması, çoğaltılması veya ticari amaçla kullanılması yasaktır.
