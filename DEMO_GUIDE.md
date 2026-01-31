# 🎯 OpenClinica Canlı Demo Rehberi

**Hazırlayan:** Göksu, Yiğit, Nazlı, Yüsra  
**Ders:** SOFT3215 - Software Architecture  
**Tarih:** 15 Ocak 2026

---

## 📋 İçindekiler

1. [Demo Senaryosu](#demo-senaryosu)
2. [Hazırlık Adımları](#hazırlık-adımları)
3. [Sunumda Gösterilecekler](#sunumda-gösterilecekler)
4. [Konuşma Metni](#konuşma-metni)
5. [Sorun Giderme](#sorun-giderme)

---

## 🎬 Demo Senaryosu

### Demo Türü: **Kod Analizi + Mimari Gösterimi**

Bu demo, OpenClinica projesinin:
- ✅ **Derlenmesini** (Build Success)
- ✅ **Mimari yapısını** (Diyagramlar)
- ✅ **Kod kalitesini** (SonarQube raporları)
- ✅ **Modüler yapısını** (Core, Web, WS)

gösterecektir.

---

## 🛠️ Hazırlık Adımları

### 1. Derleme (Build) ✅

Sunum öncesi projeyi derleyin:

```powershell
cd C:\Users\PC\Desktop\File\Project\SoftArchtOpenClinica-master
mvn clean compile -DskipTests
```

**Sonuç:**
```
BUILD SUCCESS
Total time: 48.943 s
```

### 2. PlantUML Diyagramları Hazırlama

VS Code'da PlantUML uzantısını kurun:
```powershell
# VS Code'da Extensions > PlantUML araması yapın
```

**Gösterilecek Diyagramlar:**
- `diagrams/01-domain-model.puml` - Domain Model
- `diagrams/03-c4-context.puml` - Sistem Bağlamı
- `diagrams/04-c4-container.puml` - Container Diyagramı
- `diagrams/07-sequence-uc001.puml` - Sequence Diagram

### 3. Dosyaları Açık Tutun

VS Code'da şu dosyaları açık tutun:
1. `README.md`
2. `pom.xml` (root)
3. `core/pom.xml`
4. `web/pom.xml`
5. `diagrams/04-c4-container.puml`

---

## 📊 Sunumda Gösterilecekler

### BÖLÜM 1: Proje Tanıtımı (2 dk)

**Gösterilecek:** `README.md`

**Anlatım:**
> "OpenClinica, klinik araştırmalarda veri toplama için kullanılan açık kaynaklı bir EDC sistemidir. 
> Projemiz bu sistemin mimari analizini yapmaktadır."

### BÖLÜM 2: Proje Yapısı (3 dk)

**Gösterilecek:** 
- VS Code Explorer (sol panel)
- `pom.xml` dosyaları

**Anlatım:**
> "Proje 3 ana modülden oluşuyor:
> 1. **Core**: İş mantığı ve veri erişim katmanı
> 2. **Web**: Web arayüzü (JSP, Servlets)
> 3. **WS**: Web servisleri (SOAP)"

**Terminal'de Göster:**
```powershell
# Proje istatistikleri
Get-ChildItem -Recurse -Include *.java | Measure-Object -Line

# Sonuç: ~1000+ Java dosyası
```

### BÖLÜM 3: Build Süreci (2 dk)

**Terminal'de Göster:**
```powershell
mvn clean compile -DskipTests
```

**Anlatım:**
> "Maven kullanarak projeyi derliyoruz. 
> BUILD SUCCESS: Proje başarıyla derlendi.
> Uyarılar: Deprecated API kullanımları - Java 7'den Java 17'ye geçiş nedeniyle."

### BÖLÜM 4: Mimari Diyagramlar (5 dk)

#### 4.1 Domain Model
**Göster:** `diagrams/01-domain-model.puml`

**Anlatım:**
> "Domain modelimizde ana varlıklar:
> - Study (Çalışma)
> - Subject (Hasta)
> - Event (Ziyaret)
> - CRF (Veri Formu)
> - ItemData (Veri)"

#### 4.2 C4 Context Diagram
**Göster:** `diagrams/03-c4-context.puml`

**Anlatım:**
> "Sistem dış dünyayla şu aktörlerle etkileşir:
> - Araştırmacılar
> - Veri girişçileri
> - Sistem yöneticileri
> - Veritabanı (PostgreSQL)"

#### 4.3 C4 Container Diagram
**Göster:** `diagrams/04-c4-container.puml`

**Anlatım:**
> "Container seviyesinde:
> - Web Application (JSP/Servlet)
> - Core Library (Business Logic)
> - Web Services (SOAP)
> - Database (PostgreSQL/MySQL)"

#### 4.4 Sequence Diagram
**Göster:** `diagrams/07-sequence-uc001.puml`

**Anlatım:**
> "Veri girişi akışı:
> 1. Kullanıcı web arayüzünden form açar
> 2. Servlet isteği Core katmanına iletir
> 3. Core DAO üzerinden DB'ye erişir
> 4. Sonuç kullanıcıya gösterilir"

### BÖLÜM 5: Kod İncelemesi (3 dk)

**Gösterilecek Dosyalar:**

1. **Entity Sınıfı:**
```java
// core/src/main/java/org/akaza/openclinica/bean/managestudy/StudyBean.java
```

**Anlatım:**
> "StudyBean: Bir klinik çalışmayı temsil eder.
> JavaBean pattern kullanılmış."

2. **DAO Sınıfı:**
```java
// core/src/main/java/org/akaza/openclinica/dao/managestudy/StudyDAO.java
```

**Anlatım:**
> "Data Access Object pattern.
> JDBC ile doğrudan SQL sorguları."

3. **Controller:**
```java
// web/src/main/java/org/akaza/openclinica/control/managestudy/CreateStudyServlet.java
```

**Anlatım:**
> "Servlet tabanlı controller.
> MVC pattern'ın klasik uygulaması."

### BÖLÜM 6: SonarQube Analizi (2 dk)

**Göster:** `sonarqube.md`

**Anlatım:**
> "Kod kalitesi analizi sonuçları:
> - Security Hotspots: X adet
> - Code Smells: Y adet
> - Technical Debt: Z saat"

### BÖLÜM 7: Mimari Kararlar (2 dk)

**Göster:** `OpenClinica_Architecture_Report.md`

**Anlatım:**
> "Önemli mimari kararlar:
> - Monolitik mimari
> - 3-tier architecture
> - JDBC ile doğrudan DB erişimi
> - Servlet/JSP web katmanı"

---

## 🎤 Konuşma Metni (Detaylı)

### GİRİŞ (30 saniye)

> "Merhaba, ben [İsim]. Bugün OpenClinica projesinin mimari analizini sunacağız.
> OpenClinica, klinik araştırmalarda elektronik veri toplama için kullanılan 
> açık kaynaklı bir sistemdir. Projemizde bu sistemin mimarisini detaylı 
> olarak inceledik."

### PROJE YAPISI (1 dk)

> "İlk olarak proje yapısına bakalım. [VS Code Explorer'ı göster]
> 
> Proje Maven tabanlı, çok modüllü bir yapıya sahip:
> 
> 1. **Core modülü**: İş mantığını içerir. Entity sınıfları, DAO'lar, 
>    servis katmanı burada.
> 
> 2. **Web modülü**: Web arayüzünü içerir. JSP sayfaları, Servlet'ler, 
>    controller'lar burada.
> 
> 3. **WS modülü**: SOAP web servislerini içerir.
> 
> [Terminal'i göster]
> Toplam 1000'den fazla Java dosyası var."

### BUILD SÜRECİ (1 dk)

> "Şimdi projeyi derleyelim. [Terminal'e geç]
> 
> [Komutu çalıştır: mvn clean compile]
> 
> Maven bağımlılıkları indiriyor... Core modülünü derliyor... 
> Web modülünü derliyor... WS modülünü derliyor...
> 
> [BUILD SUCCESS görününce]
> Evet, proje başarıyla derlendi! 48 saniyede tamamlandı.
> Bazı uyarılar var, bunlar deprecated API kullanımlarından kaynaklanıyor.
> Proje Java 7 için yazılmış, biz Java 17 kullanıyoruz."

### MİMARİ DİYAGRAMLAR (4 dk)

#### Domain Model

> "Şimdi mimari diyagramlarımıza bakalım. [domain-model.puml'u aç]
> 
> Domain modelimiz sistemdeki ana varlıkları gösteriyor:
> - Study: Klinik çalışma
> - Subject: Hasta/katılımcı
> - StudyEvent: Hasta ziyareti
> - CRF: Veri toplama formu
> - ItemData: Form verileri
> 
> Aralarındaki ilişkiler de görülüyor. Örneğin bir Study'nin birden fazla 
> Subject'i olabilir."

#### C4 Context

> "Context diyagramında [c4-context.puml'u aç] sistemin dış dünyayla 
> etkileşimini görüyoruz:
> 
> - Araştırmacılar: Çalışma tasarlar
> - Veri girişçileri: Form doldurur
> - Sistem yöneticileri: Kullanıcı yönetimi yapar
> - Veritabanı: PostgreSQL veya MySQL kullanılıyor"

#### C4 Container

> "Container seviyesinde [c4-container.puml'u aç] sistemin içyapısı:
> 
> - Web Application: Tarayıcıda çalışan JSP/Servlet uygulaması
> - Core Library: İş mantığı ve veri erişimi
> - Web Services: SOAP servisleri
> - Database: İlişkisel veritabanı
> 
> Bunlar arasındaki iletişim protokolleri de belirtilmiş."

#### Sequence Diagram

> "Son olarak bir kullanım senaryosu [sequence-uc001.puml'u aç]:
> Veri girişi akışı:
> 
> 1. Kullanıcı web arayüzünden form açar
> 2. HTTP isteği Servlet'e gider
> 3. Servlet, Core katmanındaki servisi çağırır
> 4. Servis, DAO üzerinden veritabanına erişir
> 5. Sonuç kullanıcıya HTML olarak dönülür"

### KOD İNCELEMESİ (2 dk)

> "Şimdi kod seviyesine inelim. [StudyBean.java'yı aç]
> 
> Bu bir Entity sınıfı, JavaBean pattern kullanılmış.
> Getters, setters var. Basit bir POJO.
> 
> [StudyDAO.java'yı aç]
> Bu ise Data Access Object. JDBC kullanarak doğrudan SQL sorguları 
> çalıştırıyor. ORM kullanılmamış.
> 
> [CreateStudyServlet.java'yı aç]
> Controller katmanı. Servlet tabanlı, klasik MVC pattern."

### SONUÇ (30 saniye)

> "Özetlersek:
> - Monolitik, 3-katmanlı mimari
> - Servlet/JSP tabanlı web katmanı
> - JDBC ile veri erişimi
> - Maven build sistemi
> - Modüler yapı (core, web, ws)
> 
> Sorularınızı alayım."

---

## ⚠️ Sorun Giderme

### Build Hatası Alırsanız

```powershell
# Önbelleği temizle
mvn clean

# Tekrar dene
mvn compile -DskipTests
```

### Diyagramlar Görünmüyorsa

1. VS Code'da PlantUML uzantısını kurun
2. Graphviz'i kurun: `choco install graphviz`
3. Diyagram dosyasını açın
4. `Alt + D` ile preview'ı açın

### Java Uyarıları

Normal! Java 7 → Java 17 uyumluluk uyarıları.
Derleme başarılı, uyarılar demoyu etkilemez.

---

## 📝 Demo Checklist

### Sunum Öncesi (15 dk önce)

- [ ] VS Code'u aç
- [ ] Projeyi aç: `C:\Users\PC\Desktop\File\Project\SoftArchtOpenClinica-master`
- [ ] Terminal'de proje dizinine geç
- [ ] Build yap: `mvn clean compile -DskipTests`
- [ ] Dosyaları hazırla:
  - [ ] README.md
  - [ ] pom.xml
  - [ ] diagrams/04-c4-container.puml
  - [ ] core/src/main/java/org/akaza/openclinica/bean/managestudy/StudyBean.java
- [ ] PlantUML preview'larını aç
- [ ] Tarayıcıda SonarQube raporunu aç (varsa)

### Sunum Sırası

1. ✅ Giriş + Proje tanıtımı
2. ✅ Proje yapısı (VS Code Explorer)
3. ✅ Build gösterisi (Terminal)
4. ✅ Diyagramlar (PlantUML)
5. ✅ Kod incelemesi
6. ✅ Sonuç + Sorular

### Sonrası

- [ ] Sorular cevapla
- [ ] GitHub repo linkini paylaş
- [ ] Raporu paylaş

---

## 🎯 İpuçları

1. **Konuşurken sakin olun**: Her şeyi açıklama gereği yok
2. **Diyagramlara odaklanın**: Görsellik çok etkili
3. **Build başarısını vurgulayın**: "Proje çalışıyor!"
4. **Sorulara hazırlıklı olun**:
   - Neden monolitik? → Legacy proje
   - Neden ORM yok? → JDBC performansı
   - Neden Servlet? → Proje eskiliği (2000'ler)

---

## 📚 Ek Kaynaklar

- [OpenClinica Resmificial Docs](https://docs.openclinica.com/)
- [PlantUML Dökümantasyonu](https://plantuml.com/)
- [C4 Model](https://c4model.com/)
- GitHub Repo: https://github.com/TurkishKEBAB/SoftArchtOpenClinica

---

## ✨ Başarılar!

**Unutmayın:**
- 😊 Gülümseyin
- 🎯 Özgüvenle konuşun
- 👥 Dinleyicilerle göz teması kurun
- ⏱️ Zamanı takip edin
- 💪 Başarırsınız!

---

**Son Güncelleme:** 15 Ocak 2026  
**Hazırlayan:** GitHub Copilot 🤖
