# 📊 OpenClinica Sunum - Diagram Özet Notları

## 📌 Chapter 3: Mimari Görünümler (Architecture Views)

### 🔷 1. C4 Context Diagram (Sistem Bağlam Diyagramı)
**Dosya:** `diagrams/03-c4-context.md` | `diagrams/03-c4-context.png`

**Ne gösterir?**
- OpenClinica sistemi ve çevresiyle etkileşimleri
- Sistemle etkileşen kullanıcı rolleri (7 farklı rol)
- Dış sistemlerle entegrasyonlar

**Önemli Noktalar:**
- **İnsan Aktörler:** Site Investigator, Study Coordinator, Subject, Data Manager, Clinical Monitor, Sponsor, System Admin
- **Dış Sistemler:** EHR, Lab, Randomization, Email, Statistics Tools
- **Protokoller:** HTTPS (kullanıcılar), HL7 FHIR (EHR), HL7 v2 (Lab), REST (Randomization), SMTP (Email), CDISC ODM (Statistics)
- **Veri Akışı:** EHR ve Lab'dan VERİ GİRİŞİ, Email ve Statistics'e VERİ ÇIKIŞI

**Sunum Sırasında Vurgulanacaklar:**
- Sistemin tüm paydaşlarıyla kapsamlı etkileşimi
- Standart protokol kullanımı (HL7, CDISC)
- Çift yönlü veri akışı

---

### 🔷 2. C4 Container Diagram (Konteyner Diyagramı)
**Dosya:** `diagrams/04-c4-container.md` | `diagrams/04-c4-container.png`

**Ne gösterir?**
- OpenClinica'nın ana bileşenleri (konteynerleri)
- 3 katmanlı mimari yapı

**Konteynerler:**
1. **Web UI** - JSP/HTML/JS → Stateless presentation
2. **Application Server** - Java/Spring/Tomcat → Business logic
3. **Clinical Database** - PostgreSQL → Data storage

**Bağlantı Tablosu:**
| From | To | Protocol | Açıklama |
|------|-----|----------|----------|
| User | Web UI | HTTPS | Kullanıcı etkileşimi |
| Web UI | App Server | HTTP/REST | İç API |
| App Server | Database | JDBC/SQL | Veri kalıcılığı |
| EHR | App Server | HL7 FHIR | Hasta verisi import |
| Lab | App Server | HL7 v2 | Lab sonuçları import |
| Randomization | App Server | REST | Tedavi ataması |
| App Server | Email | SMTP | Bildirimler |
| App Server | Statistics | CDISC ODM | Veri export |

**Sunum Sırasında Vurgulanacaklar:**
- Klasik 3-tier architecture
- Her dış sistem bağımsız bağlantı (zincirleme yok)
- Stateless web tier (ölçeklenebilirlik için önemli)

---

### 🔷 3. C4 Component Diagram (Bileşen Diyagramı)
**Dosya:** `diagrams/05-c4-component.md` | `diagrams/05-c4-component.png`

**Ne gösterir?**
- Application Server içindeki ana bileşenler
- Spring framework kullanımı

**Ana Bileşenler:**
1. **Authentication** - Spring Security
2. **Study Management** - CRF tasarımı
3. **Data Entry** - Veri girişi
4. **Query Management** - Sorgu yönetimi
5. **Audit Trail** - Denetim kaydı
6. **Reporting** - Raporlama
7. **Integration** - Spring Integration

**Bileşen Bağımlılıkları:**
- Data Entry → Study Management
- Data Entry → Audit Trail
- Query Management → Audit Trail
- Report → Study Management
- Integration → Study Management

**Sunum Sırasında Vurgulanacaklar:**
- Her işlev ayrı Spring service
- Audit Trail kritik işlemleri kaydeder (Data Entry, Query)
- Spring Security ile merkezi kimlik doğrulama
- Tüm bileşenler database'e direkt erişim (DAO pattern)

---

### 🔷 4. Package Diagram (Geliştirme Görünümü)
**Dosya:** `diagrams/06-package-diagram.md` | `diagrams/06-package-diagram.png`

**Ne gösterir?**
- Kod organizasyonu (3 modül)
- Paket bağımlılıkları

**3 Ana Modül:**

**1. web module** (org.akaza.openclinica.*)
- `control` - Servlet Controllers
- `controller` - REST Controllers
- `view` - View Helpers

**2. core module** (org.akaza.openclinica.*)
- `service` - Business Services
- `logic` - Business Rules
- `dao` - Data Access Objects
- `bean` - Domain Entities
- `domain` - Domain Objects

**3. ws module** (org.akaza.openclinica.*)
- `ws` - Web Services
- `integration` - HL7/CDISC Adapters

**Katman Bağımlılıkları:**
```
web → service → dao → bean/domain
ws → service
```

**Sunum Sırasında Vurgulanacaklar:**
- Temiz katmanlı mimari (layered architecture)
- Core module merkezi (tüm business logic burada)
- web ve ws modülleri core'u kullanır (tekrar kullanılabilirlik)

---

### 🔷 5. Sequence Diagram - UC001 (Subject Enrollment)
**Dosya:** `diagrams/07-sequence-uc001.md` | `diagrams/07-sequence-uc001.png`

**Ne gösterir?**
- Hasta kaydı senaryosu
- Adım adım mesaj akışı

**Akış (13 adım):**
1-5. **Hazırlık:** Form açılır, study konfigürasyonu yüklenir
6-8. **Kayıt:** Subject verisi girilir, validate edilir, DB'ye INSERT
9-10. **Opsiyonel:** Randomization (tedavi ataması)
11-12. **Audit:** Enrollment logu kaydedilir
13. **Onay:** Kullanıcıya başarı mesajı

**Aktörler:**
- Site Investigator (kullanıcı)
- Web UI
- Study Service
- Database
- Audit Service

**Sunum Sırasında Vurgulanacaklar:**
- Her işlem audit trail'e kaydedilir (regulatory requirement)
- Randomization opsiyonel (çalışma tipine göre)
- Validation business layer'da (Study Service)

---

### 🔷 6. State Diagram - Query Resolution
**Dosya:** `diagrams/08-state-diagram.md` | `diagrams/08-state-diagram.png`

**Ne gösterir?**
- Discrepancy Note (veri tutarsızlığı notu) yaşam döngüsü
- Durum geçişleri

**Durumlar:**
| Durum | Açıklama | Sorumlu Kişi |
|-------|----------|-------------|
| NEW | Yeni oluşturuldu | Data Manager |
| OPEN | Atandı, yanıt bekliyor | Site Investigator |
| ANSWERED | Yanıt verildi | Data Manager |
| ESCALATED | Sponsor'a yükseltildi | Sponsor |
| CLOSED | Çözüldü | - |

**Geçişler:**
- NEW → OPEN (atama)
- OPEN → ANSWERED (site yanıt verir)
- ANSWERED → CLOSED (DM kabul eder)
- ANSWERED → OPEN (DM reddeder)
- OPEN → ESCALATED (yükseltme)
- ESCALATED → CLOSED (sponsor çözümleme)

**Sunum Sırasında Vurgulanacaklar:**
- Query resolution critical kalite kontrol mekanizması
- Geri döngü var (ANSWERED → OPEN) - iteratif süreç
- Escalation mekanizması (karmaşık problemler için)

---

### 🔷 7. Connectors View (Bağlayıcı Görünümü)
**Dosya:** `diagrams/09-connectors-view.md` | `diagrams/09-connectors-view.png`

**Ne gösterir?**
- Tüm sistem bağlantıları (internal + external)
- 3 katman + external systems

**Connector Envanteri:**
| ID | From → To | Protocol | Tip |
|----|-----------|----------|-----|
| C1 | Browser → Web UI | HTTPS | External |
| C2 | Web UI → Controllers | HTTP/REST | Internal |
| C3 | Controllers → Services | Method Call | Internal |
| C4 | Services → DAO | Method Call | Internal |
| C5 | DAO → Database | JDBC | Internal |
| C6 | Integration → Services | Method Call | Internal |
| C7 | EHR → Integration | HL7 FHIR | External |
| C8 | Lab → Integration | HL7 v2 | External |
| C9 | Randomization → Integration | REST | External |
| C10 | Integration → Email | SMTP | External |
| C11 | Integration → Statistics | Files | External |

**Katmanlar:**
1. **Presentation:** Browser, Web UI
2. **Application:** Controllers, Services, Integration Adapters
3. **Data:** DAO, Database

**Sunum Sırasında Vurgulanacaklar:**
- 11 farklı connector tanımlanmış
- Integration Adapters dış sistemler için gateway
- İç bağlantılar method call (aynı JVM), dış bağlantılar network protocols

---

## 📌 Chapter 5: Ölçeklenebilirlik Çalışması (Scalability Study)

### 🔶 1. As-Is Architecture (Mevcut Mimari)
**Dosya:** `diagrams/10-scalability-as-is.md` | `diagrams/10-scalability-as-is.png`

**Ne gösterir?**
- Şu anki deployment mimarisi
- Mevcut kısıtlamalar

**Mevcut Yapı:**
```
Users → Web UI → App Server → Database
        (HTTPS)    (HTTP)      (JDBC)
```

**Kısıtlamalar:**
| Bileşen | Sorun | Etki |
|---------|-------|------|
| App Server | Tek instance | Single point of failure |
| App Server | Stateful sessions | Yatay ölçeklenemez |
| Database | Tek instance | Read scaling yok |
| Database | Replica yok | Failover yok |

**Kapasite:**
- **~100 concurrent user**
- **98.5% uptime** (yıllık ~5.5 gün downtime)

**Sorunlar:**
- ❌ Tek sunucu (SPOF - Single Point of Failure)
- ❌ Session state app server'da (horizontal scaling impossible)
- ❌ Database replica yok (read bottleneck)
- ❌ No failover (high availability yok)

**Sunum Sırasında Vurgulanacaklar:**
- Mevcut sistem küçük-orta ölçekli çalışmalar için yeterli
- Scaling yapılamaz (stateful sessions)
- 98.5% uptime iyi değil (kritik sistemler için 99.9%+ gerekir)
- To-Be architecture ile karşılaştırma yapılacak

---

## 🎯 Sunum İpuçları

### Sıralama Önerisi:
1. **Context Diagram** - Big picture (sistem sınırları)
2. **Container Diagram** - Deployment units
3. **Component Diagram** - Internal structure
4. **Package Diagram** - Code organization
5. **Connectors View** - Integration details
6. **Sequence Diagram** - Örnek akış
7. **State Diagram** - Business logic
8. **As-Is Scalability** - Mevcut durum ve sorunlar

### Her Diagram İçin Standart Format:
1. **"Bu diagram ne gösterir?"** (1 cümle)
2. **Ana bileşenleri göster** (diagram üzerinde)
3. **1-2 kritik nokta vurgula**
4. **Sonraki diagram'a geçiş** ("Şimdi içeri zoom yapalım...")

### Zamanlama:
- Context: 2 dk
- Container: 2 dk
- Component: 2 dk
- Package: 1.5 dk
- Connectors: 1.5 dk
- Sequence: 2 dk
- State: 1.5 dk
- As-Is: 2 dk
**TOPLAM: ~15 dakika**

---

## 📁 Dosya Referansları

Tüm diagramlar burada:
```
diagrams/
├── 03-c4-context.png
├── 04-c4-container.png
├── 05-c4-component.png
├── 06-package-diagram.png
├── 07-sequence-uc001.png
├── 08-state-diagram.png
├── 09-connectors-view.png
└── 10-scalability-as-is.png
```

---

**Son Güncelleme:** 15 Ocak 2026
**Hazırlayan:** GitHub Copilot
**Sunum İçin Hazırlandı** ✅
