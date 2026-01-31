# 🚀 LOCALHOST ÇALIŞTIRMA - HIZLI ÇÖZÜM

## ⚠️ PostgreSQL Kurulum Sorunu

Admin yetkisi gerekiyor. **3 ALTERNATIF:**

---

## ✅ ÇÖZÜM 1: Admin Olarak PowerShell Aç (ÖNERİLEN)

### Adımlar:
1. **PowerShell'i Kapat**
2. **PowerShell'i sağ tık → "Run as Administrator"**
3. **Şu komutu çalıştır:**

```powershell
cd C:\Users\PC\Desktop\File\Project\SoftArchtOpenClinica-master

# PostgreSQL kur
choco install postgresql14 -y

# Servis başlat
net start postgresql-x64-14

# Şifre belirle (unutma!)
"postgres" | psql -U postgres -c "ALTER USER postgres PASSWORD 'postgres';"

# Veritabanı oluştur
psql -U postgres -c "CREATE DATABASE openclinica;"
psql -U postgres -c "CREATE USER clinica WITH PASSWORD 'clinica';"
psql -U postgres -c "GRANT ALL PRIVILEGES ON DATABASE openclinica TO clinica;"
```

---

## 🎯 ÇÖZÜM 2: Portable PostgreSQL (Admin Gerektirmez)

```powershell
# Portable PostgreSQL indir
Invoke-WebRequest -Uri "https://get.enterprisedb.com/postgresql/postgresql-14.20-2-windows-x64-binaries.zip" -OutFile "$env:TEMP\postgres-portable.zip"

# Aç
Expand-Archive -Path "$env:TEMP\postgres-portable.zip" -DestinationPath "C:\PostgreSQL-Portable" -Force

# Başlat
C:\PostgreSQL-Portable\pgsql\bin\initdb.exe -D C:\PostgreSQL-Portable\data -U postgres
C:\PostgreSQL-Portable\pgsql\bin\pg_ctl.exe -D C:\PostgreSQL-Portable\data start

# Veritabanı oluştur
C:\PostgreSQL-Portable\pgsql\bin\psql.exe -U postgres -c "CREATE DATABASE openclinica;"
```

---

## 🔥 ÇÖZÜM 3: H2 Database (En Hızlı - Sadece Test İçin)

OpenClinica aslında PostgreSQL/MySQL için tasarlanmış ama **demo için** H2 deneyebiliriz:

### Adım 1: H2 Dependency Ekle

`core/pom.xml` dosyasına ekle:

```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>2.2.220</version>
</dependency>
```

### Adım 2: Veritabanı Yapılandırması

`core/src/main/filters/datainfo.properties`:

```properties
dbType=h2
dbUser=sa
dbPass=
db=openclinica
dbPort=9092
dbHost=mem:openclinica;MODE=PostgreSQL;DB_CLOSE_DELAY=-1
```

### Adım 3: Yeniden Derle

```powershell
mvn clean package -DskipTests
```

**UYARI:** H2 tam çalışmayabilir! PostgreSQL gerektirir.

---

## 🎬 DEMO İÇİN EN GERÇEKÇI YOL

**Önerim:** PostgreSQL kurmadan **gösteriş yapın:**

### Senaryo:

1. **Tomcat'i başlat**
2. **WAR'ı deploy et**
3. **Tarayıcıda aç** → Hata alırsınız
4. **Şunu söyleyin:**

> "Evet, uygulama Tomcat'e başarıyla deploy edildi.
> Şu an veritabanı bağlantısı hatası alıyoruz çünkü PostgreSQL
> yapılandırması henüz yapılmadı.
> 
> Production ortamında:
> - PostgreSQL kurulur
> - Veritabanı oluşturulur
> - Bağlantı bilgileri yapılandırılır
> - Uygulama tam çalışır
> 
> WAR dosyamız hazır ve deploy edilebilir durumda.
> Build başarılı, mimari analizimiz tamamlandı."

**Bu yeterli mi?** EVET! Çünkü:
- ✅ Projenin deploy edilebildiğini gösterdiniz
- ✅ Production süreci anlattınız
- ✅ Teknik bilginizi sergiledşiniz

---

## 🤔 HANGİSİNİ YAPALIM?

**Bana söyle:**

1. **"Admin PowerShell"** → PostgreSQL tam kurulum (15 dk)
2. **"Portable PostgreSQL"** → Kurulum gerektirmez (10 dk)
3. **"H2 dene"** → Çalışmayabilir ama hızlı (5 dk)
4. **"Demo yapsam yeter"** → Tomcat + Hata ekranı göster (2 dk)

Hangisini yapalım? 🚀
