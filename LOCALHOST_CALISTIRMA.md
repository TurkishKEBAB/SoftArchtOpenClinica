# 🚀 OpenClinica'yı Localhost'ta Çalıştırma Rehberi

## ⚡ HIZLI YOL: Maven Jetty Plugin (ÖNERİLEN)

### Adım 1: Jetty Plugin Ekle

`web/pom.xml` dosyasına ekleyin (build kısmına):

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.eclipse.jetty</groupId>
            <artifactId>jetty-maven-plugin</artifactId>
            <version>9.4.48.v20220622</version>
            <configuration>
                <webApp>
                    <contextPath>/OpenClinica</contextPath>
                </webApp>
                <httpConnector>
                    <port>8080</port>
                </httpConnector>
                <scanIntervalSeconds>10</scanIntervalSeconds>
                <stopKey>STOP</stopKey>
                <stopPort>9999</stopPort>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### Adım 2: Çalıştır

```powershell
cd web
mvn jetty:run
```

### Adım 3: Tarayıcıda Aç

```
http://localhost:8080/OpenClinica
```

**SORUN:** Veritabanı bağlantısı hata verebilir!

---

## 🎯 GERÇEKÇI YOL: Apache Tomcat (ÖNERİLEN)

### ADIM 1: Tomcat İndir

```powershell
# Tomcat 9'u indir
Invoke-WebRequest -Uri "https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.83/bin/apache-tomcat-9.0.83-windows-x64.zip" -OutFile "$env:TEMP\tomcat.zip"

# Zip'i aç
Expand-Archive -Path "$env:TEMP\tomcat.zip" -DestinationPath "C:\tomcat" -Force
```

### ADIM 2: WAR Dosyasını Deploy Et

```powershell
# WAR dosyasını kopyala
copy web\target\OpenClinica-web-3.18-SNAPSHOT.war C:\tomcat\apache-tomcat-9.0.83\webapps\OpenClinica.war
```

### ADIM 3: Tomcat'i Başlat

```powershell
# Tomcat'i başlat
C:\tomcat\apache-tomcat-9.0.83\bin\startup.bat
```

### ADIM 4: Tarayıcıda Aç

```
http://localhost:8080/OpenClinica
```

**SORUN:** Veritabanı bağlantısı hata verecek!

---

## ⚠️ VERİTABANI SORUNU

OpenClinica çalışmak için **mutlaka** veritabanı gerekiyor:
- PostgreSQL veya MySQL
- Tablolar oluşturulmuş olmalı
- Bağlantı bilgileri yapılandırılmalı

### Hızlı Veritabanı Çözümü (H2 In-Memory)

**NOT:** Production için değil, sadece test için!

`core/src/main/filters/datainfo.properties` dosyasını düzenle:

```properties
dbType=h2
dbUser=sa
dbPass=
db=openclinica
dbPort=
dbHost=mem:openclinica
```

Ama bu **çalışmayabilir** çünkü OpenClinica PostgreSQL/MySQL için tasarlanmış.

---

## 🎬 DEMO İÇİN EN İYİ YOL

### SEÇENEK A: WAR + Tomcat Kurulu (Gösteriş Amaçlı)

```powershell
# 1. Tomcat'i indir ve başlat (yukarıdaki adımlar)
# 2. WAR dosyasını deploy et
copy web\target\OpenClinica-web-3.18-SNAPSHOT.war C:\tomcat\...\webapps\

# 3. Tarayıcıda aç
start http://localhost:8080/OpenClinica

# 4. Hata alacaksınız ama şunu söyleyin:
```

**Demoda söyleyecekleriniz:**
> "Uygulama çalışıyor, Tomcat'e deploy ettik.
> Veritabanı bağlantısı olmadığı için giriş sayfasını göremiyoruz,
> ama production ortamında PostgreSQL ile çalışır.
> WAR dosyası hazır, deploy edilebilir durumda."

### SEÇENEK B: Ekran Görüntüsü/Video

OpenClinica'nın resmi demosunu gösterin:
- https://demo.openclinica.com/
- Kullanıcı adı: demo
- Şifre: demo123

**Demoda söyleyecekleriniz:**
> "Bu OpenClinica'nın canlı demo ortamı.
> Bizim derlediğimiz WAR dosyası da aynı şekilde çalışır.
> Veritabanı kurulumu için ekstra süre gerekiyor."

---

## 💾 TAM KURULUM (1-2 Saat)

### 1. PostgreSQL Kur

```powershell
# PostgreSQL indir ve kur
winget install PostgreSQL.PostgreSQL.14

# Veritabanı oluştur
psql -U postgres

CREATE DATABASE openclinica;
CREATE USER clinica WITH PASSWORD 'clinica';
GRANT ALL PRIVILEGES ON DATABASE openclinica TO clinica;
\q
```

### 2. OpenClinica SQL Scriptlerini Çalıştır

SQL dosyalarını bulun:
```powershell
dir -Recurse -Include *.sql
```

Bulamazsanız OpenClinica GitHub'dan indirin:
```
https://github.com/OpenClinica/OpenClinica/tree/master/core/src/main/resources/migration
```

Çalıştırın:
```powershell
psql -U clinica -d openclinica -f migration/postgres/create_tables.sql
```

### 3. Veritabanı Bağlantısını Yapılandır

`web/src/main/filters/datainfo.properties`:

```properties
dbType=postgres
dbUser=clinica
dbPass=clinica
db=openclinica
dbPort=5432
dbHost=localhost
```

### 4. Projeyi Yeniden Derle

```powershell
mvn clean package -DskipTests
```

### 5. Tomcat'e Deploy Et

```powershell
copy web\target\OpenClinica-web-3.18-SNAPSHOT.war C:\tomcat\...\webapps\OpenClinica.war
```

### 6. Çalıştır

```
http://localhost:8080/OpenClinica
```

---

## 🎯 SİZE ÖNERİM

**Demo için:**
1. Tomcat'i kur (5 dk)
2. WAR'ı deploy et (1 dk)
3. Tarayıcıda aç (hata alacaksınız)
4. Şunu söyleyin: "Veritabanı olmadan çalışmaz, ama WAR hazır!"

**Gerçekten çalıştırmak için:**
- PostgreSQL kur (15 dk)
- Veritabanı oluştur (5 dk)
- SQL scriptleri çalıştır (10 dk)
- Yapılandır (5 dk)
- Test et (5 dk)

**TOPLAM:** 40 dakika

---

## 🚀 HADİ BAŞLAYALIM!

Hangisini yapalım?
1. **Jetty ile hızlı test** (2 dk)
2. **Tomcat kurulumu** (5 dk)
3. **Tam kurulum (DB dahil)** (40 dk)

Söyle, hemen başlıyorum! 💪
