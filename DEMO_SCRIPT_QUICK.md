# 🎤 OpenClinica Demo - Hızlı Sunum Scripti

**Süre:** 5-7 dakika
**Tarih:** 15 Ocak 2026

---

## 📍 AÇILIŞ (30 sn)

**[Ekranı göster]**

> "Merhaba! OpenClinica'nın mimari analizini sunacağız.
> OpenClinica = Klinik araştırmalarda elektronik veri toplama sistemi.
> Açık kaynak, Java tabanlı."

---

## 📍 PROJE YAPISI (1 dk)

**[VS Code Explorer göster]**

> "Proje 3 modülden oluşuyor:"

```
📦 OpenClinica
├── 📁 core      → İş mantığı + Veri erişimi
├── 📁 web       → Web arayüzü (JSP/Servlet)
└── 📁 ws        → SOAP Web servisleri
```

> "Maven projesi. 1000+ Java dosyası."

**[Terminal göster]**
```powershell
mvn clean compile -DskipTests
```

> "Proje derleniyor... [Bekle] ...BUILD SUCCESS! ✅"

---

## 📍 MİMARİ DİYAGRAMLAR (3 dk)

### 1️⃣ Domain Model

**[01-domain-model.puml göster]**

> "Ana varlıklar:
> - **Study**: Klinik çalışma
> - **Subject**: Hasta
> - **CRF**: Veri formu
> - **ItemData**: Form verileri"

### 2️⃣ C4 Context

**[03-c4-context.puml göster]**

> "Sistemle etkileşenler:
> - Araştırmacılar
> - Veri girişçileri
> - Sistem yöneticileri
> - PostgreSQL/MySQL"

### 3️⃣ C4 Container

**[04-c4-container.puml göster]**

> "İç yapı:
> - Web App (JSP/Servlet)
> - Core Library
> - Web Services (SOAP)
> - Database"

### 4️⃣ Sequence Diagram

**[07-sequence-uc001.puml göster]**

> "Veri girişi akışı:
> Kullanıcı → Servlet → Service → DAO → Database → Geri"

---

## 📍 KOD İNCELEME (1.5 dk)

### Entity

**[StudyBean.java göster]**

> "Entity sınıfı. JavaBean pattern. Getters/Setters."

### DAO

**[StudyDAO.java göster]**

> "Data Access Object. JDBC kullanıyor. Direct SQL."

### Controller

**[CreateStudyServlet.java göster]**

> "Servlet controller. Klasik MVC."

---

## 📍 MİMARİ KARARLAR (1 dk)

> "**Ana kararlar:**
> 
> ✅ Monolitik mimari
> ✅ 3-tier architecture
> ✅ JDBC (ORM yok)
> ✅ Servlet/JSP
> ✅ Maven build
> 
> **Neden bu kararlar?**
> → Legacy proje (2000'ler)
> → Performans odaklı
> → Basitlik"

---

## 📍 SONUÇ (30 sn)

> "**Özetlersek:**
> - ✅ Çalışan bir sistem (BUILD SUCCESS)
> - ✅ Modüler yapı
> - ✅ Klasik ama sağlam mimari
> - ✅ Açık kaynak topluluk projesi
> 
> **Sorular?** 🙋"

---

## ⚡ HIZLI NOTLAR

### Olası Sorular ve Cevaplar

**S: Neden ORM yok?**
✅ "Performance. JDBC daha hızlı. Legacy kod."

**S: Modern değil mi?**
✅ "2000'lerde yazılmış. O dönem için standart. Hala kullanımda."

**S: Microservice olabilir mi?**
✅ "Evet, modüller ayrılabilir. Ama büyük refactoring gerekir."

**S: Güvenlik?**
✅ "HIPAA compliant. Medical data için güvenlik katmanları var."

**S: Performans?**
✅ "Büyük çalışmalarda test edilmiş. Binlerce kullanıcı destekliyor."

---

## 🎯 DEMO FLOW

```
1. Açılış slide
2. VS Code aç
3. Explorer göster
4. Build yap (terminal)
5. Diyagram 1 (domain)
6. Diyagram 2 (context)
7. Diyagram 3 (container)
8. Diyagram 4 (sequence)
9. Kod göster (3 dosya)
10. Sonuç slide
11. Sorular
```

---

## ⏱️ ZAMAN DAĞI

| Bölüm | Süre |
|-------|------|
| Açılış | 30s |
| Proje yapısı | 1 dk |
| Build | 30s |
| Diyagramlar | 3 dk |
| Kod | 1.5 dk |
| Sonuç | 30s |
| **TOPLAM** | **~7 dk** |

---

## 📋 CHECKLIST

### Öncesi
- [ ] Laptop şarjda
- [ ] Projeyı aç
- [ ] Build başarılı
- [ ] Diyagramlar hazır
- [ ] Terminal temiz

### Sırasında
- [ ] Yavaş konuş
- [ ] Ekranı göster
- [ ] Göz teması
- [ ] Zamanı takip et

### Sonrası
- [ ] Soruları cevapla
- [ ] Teşekkür et
- [ ] İletişim bilgisi paylaş

---

## 💡 İPUÇLARI

1. **Build sırasında konuş**: "Maven bağımlılıkları indiriyor..."
2. **Diyagramlara zoom yap**: Detaylar görünsün
3. **Kodu scrolllama**: Statik göster
4. **Hata olursa sakin kal**: "Bu da gerçek hayat!"
5. **Zamanı ayarla**: Fazlaysa kod bölümünü kısalt

---

## 🚨 ACİL DURUM PLANI

### Build Başarısız Olursa
> "Daha önce başarıyla derledik. Şimdi önceki sonucu gösterelim."

### Diyagram Açılmazsa
> "Diyagramların PDF versiyonunu gösterelim."

### Terminal Donarsa
> "Başka bir terminal açalım. Bu arada diyagramları gösterelim."

### İnternet Kesilirse
> "Offline çalışabiliriz. Proje lokal."

---

**BAŞARILAR! 🎉**

> "En önemli şey: **ÖZGÜVENLİ OLMAK!**
> Projeyi çok iyi biliyorsunuz.
> Sadece gösterin! 💪"
