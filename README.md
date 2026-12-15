# Fileler: Halı Saha Rezervasyon Sistemi

Tesislerdeki sahalar için saat dilimi bazlı rezervasyon yapılabilen bir ASP.NET Core MVC uygulaması. **Geliştirme aşamasında.**

## Veri modeli

- `Facility`: Tesis (ad, şehir, adres)
- `Field`: Tesise ait saha
- `TimeSlot`: Sahanın saat dilimleri
- `Reservation`: Kullanıcının belirli bir gün ve saat için rezervasyonu
- `User`: Kullanıcı

## Teknolojiler

.NET 10 · ASP.NET Core MVC · Entity Framework Core (SQL Server)

## Çalıştırma

1. Depoyu klonla: `git clone https://github.com/Mehmet4602can/Fileler.git`
2. `Fileler.slnx` dosyasını Visual Studio ile aç (ya da proje klasöründe `dotnet run`).
3. Yerelde bir SQL Server çalışıyor olmalı. Bağlantı `Program.cs` içinde `localhost / FilelerDB` olarak tanımlı.

## Yol haritası

- [x] Veritabanı ve model yapısı
- [x] Geçici arayüz
- [ ] Kullanıcı girişi
- [ ] Rezervasyon oluşturma / iptal
- [ ] Dolu saatlerin takvimde gösterilmesi
