# 🌐 NetCoreAI Multi API Projects

Bu repo, **.NET 8** kullanılarak hazırlanmış üç farklı API tabanlı uygulamayı içermektedir:  
- ASP.NET Core Web API (EF Core + Swagger)  
- ASP.NET Core MVC UI (API Consume)  
- RapidAPI üzerinden dış veri tüketimi (IMDB Top 100 Series)  

---

## 📂 Projeler

### 1️⃣ Project01_ApiDemo
- **Tür:** ASP.NET Core Web API  
- **Amaç:** Entity Framework Core kullanarak veritabanı işlemleri yapmak ve Swagger/OpenAPI üzerinden API uç noktalarını test etmek.  
- **Özellikler:**  
  - `ApiContext` (DbContext) ile SQL Server bağlantısı  
  - CRUD Controller’lar  
  - Swagger arayüzü ile API testi  

 **➡️ Çalıştırmak için:**

cd NetCoreAI.Project01_ApiDemo
dotnet run

Ardından **https://localhost:5001/swagger** adresinden API uç noktalarını test edebilirsiniz.


## 2️⃣ Project02_ApiConsumeUI

Tür: ASP.NET Core MVC Web Uygulaması

Amaç: Harici API’leri tüketerek kullanıcıya görsel arayüzde veri sunmak.

Özellikler:

HttpClient ile API istekleri

MVC Controller + View yapısı

Default route: /Home/Index

**➡️ Çalıştırmak için:**
cd NetCoreAI.Project02_ApiConsumeUI
dotnet run

## 3️⃣ Project03_RapidApi

Tür: Konsol Uygulaması

Amaç: RapidAPI üzerinden IMDB Top 100 Series verilerini çekmek.

Özellikler:

RapidAPI key ile kimlik doğrulama

JSON parse işlemleri (Newtonsoft.Json)

Konsolda dizi listesi (rank, title, rating, year)

 **➡️ Çalıştırmak için:**
cd NetCoreAI.Project03_RapidApi
dotnet run


# 📌 Örnek Çıktı:
<img width="1919" height="1122" alt="image" src="https://github.com/user-attachments/assets/014dc639-2513-4b3c-b77b-577282733bf9" />

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/b57db93b-4f72-4105-b6af-ef1dd6f0daab" />



## ⚙️ Genel Kurulum

1. Projeyi klonlayın:
git clone https://github.com/<kullanici-adiniz>/NetCoreAI-MultiApiProjects.git
cd NetCoreAI-MultiApiProjects

2. Her proje için appsettings.json içine gerekli API key ve connection string bilgilerini ekleyin.

3. Çalıştırmak istediğiniz projeye gidip dotnet run komutunu çalıştırın.


### 📌 Kullanılan Teknolojiler

**.NET 8 / ASP.NET Core**

**Entity Framework Core (SQL Server)**

**Swagger / OpenAPI**

**HttpClient ile API tüketimi**

**RapidAPI (IMDB Top 100 API)**

**Newtonsoft.Json ile JSON işleme**

## ✍️ Not: bin/ ve obj/ klasörleri .gitignore ile dışlanmıştır.

---

👉 İstersen ben bunu sana **tek bir README.md dosyası halinde** export edip projeye koyabileceğin şekilde verebilirim. İstiyor musun?
