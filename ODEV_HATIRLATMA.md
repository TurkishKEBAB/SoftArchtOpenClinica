# Software Architecture Ödev Dokümantasyonu

**Proje:** OpenClinica (Open Source Electronic Data Capture System)  
**Ders:** SOFT3215 - Software Architecture  
**Grup:** H (Göksu, Yiğit, Nazlı, Yüsra)  
**Son güncelleme:** Ocak 2026

---

## İçindekiler

1. [Temel Kavramlar](#temel-kavramlar)
2. [HW1 - Sistem Analizi](#hw1---sistem-analizi)
3. [Diagram Detayları](#diagram-detayları)
4. [HW2 - Mimari Görünümler](#hw2---mimari-görünümler)
5. [HW3 - Planlanan](#hw3---planlanan)

---

# Temel Kavramlar

## UML (Unified Modeling Language)

Yazılım sistemlerini görselleştirmek, tasarlamak ve dokümante etmek için kullanılan standart bir notasyon sistemidir.

### UML Diagram Kategorileri

| Kategori | Açıklama | Örnekler |
|----------|----------|----------|
| **Structural (Yapısal)** | Sistemin statik yapısını gösterir | Class, Component, Deployment |
| **Behavioral (Davranışsal)** | Sistemin dinamik davranışını gösterir | Use Case, Sequence, Activity |

---

## C4 Model

Yazılım mimarisini 4 farklı detay seviyesinde gösteren bir modelleme yaklaşımıdır.

### 4 Seviye

| Seviye | Soru | Hedef Kitle |
|--------|------|-------------|
| **Context** | Sistem ne yapıyor ve kimlerle etkileşiyor? | Tüm paydaşlar |
| **Container** | Sistem hangi uygulamalardan oluşuyor? | Teknik ekip |
| **Component** | Her uygulama içinde hangi bileşenler var? | Geliştiriciler |
| **Code** | Kod nasıl organize edilmiş? | Geliştiriciler |

---

## Domain Model (Class Diagram)

Sistemdeki temel kavramları ve bunların ilişkilerini gösteren UML Class Diagram'dır.

### Temel Elemanlar

**Class Yapısı:**
```
┌─────────────────────────┐
│       <<entity>>        │
│      ClassName          │
├─────────────────────────┤
│ +attribute: Type        │
├─────────────────────────┤
│ +method(): ReturnType   │
└─────────────────────────┘
```

### Visibility Sembolleri

| Sembol | Anlamı | Açıklama |
|--------|--------|----------|
| `+` | public | Herkes erişebilir |
| `-` | private | Sadece kendi sınıfı |
| `#` | protected | Kendisi ve alt sınıfları |
| `~` | package | Aynı paket içinden |

### İlişki Tipleri

```
A ─────────── B     Association
A ───────────> B    Directed Association
A ◇────────── B     Aggregation
A ◆────────── B     Composition
A ─────|>───── B    Inheritance
A - - -|>- - - B    Realization
A - - - - - -> B    Dependency
```

### Multiplicity Notasyonu

| Notasyon | Anlamı |
|----------|--------|
| `1` | Tam olarak 1 |
| `0..1` | 0 veya 1 |
| `*` veya `0..*` | 0 veya daha fazla |
| `1..*` | En az 1 |

---

## Use Case Diagram

Sistemin fonksiyonelliğini ve kullanıcılarını gösteren UML davranışsal diagramıdır.

### Temel Elemanlar

| Eleman | Açıklama |
|--------|----------|
| **Actor** | Sistemle etkileşen kişi veya dış sistem |
| **Use Case** | Sistemin sağladığı fonksiyon |
| **System Boundary** | Sistemin sınırları |
| **Association** | Aktör ile use case arasındaki bağlantı |

### İlişki Stereotypes

| İlişki | Anlamı | Örnek |
|--------|--------|-------|
| `<<include>>` | Zorunlu dahil etme | "Enter Data" includes "Validate Data" |
| `<<extend>>` | Opsiyonel genişletme | "Create Query" extends "Enter Data" |
| `<<triggers>>` | Tetikleme | "Enroll Subject" triggers "Audit Trail" |

---

## C4 Context Diagram

Sistemin kuş bakışı görünümüdür. Sistemi bir kara kutu olarak gösterir ve dış dünyayla ilişkilerini tanımlar.

### Temel Elemanlar

| Eleman | Açıklama |
|--------|----------|
| **Person** | Sistemi kullanan kişi |
| **Software System** | Analiz edilen sistem |
| **External System** | Dış sistemler |
| **Relationship** | Etkileşim ve protokol |

---

## C4 Container Diagram

Sistemin ana parçalarını (containers) gösteren görünümdür.

### Container Tanımı

Kod çalıştıran veya veri saklayan bağımsız bir birim:
- Web uygulaması
- API sunucusu
- Veritabanı
- Message queue
- File storage

### Container Kutusu Formatı

```
┌─────────────────────────────┐
│  Container Name             │
│  [Container Type]           │
│  Technology Stack           │
│  Açıklama                   │
└─────────────────────────────┘
```

---

## C4 Component Diagram

Bir container'ın iç yapısını gösteren en detaylı C4 görünümüdür.

### Component Tipleri

| Tip | Açıklama | Örnek |
|-----|----------|-------|
| `[Controller]` | HTTP request işleme | UserController |
| `[Service]` | İş mantığı | OrderService |
| `[Repository]` | Veritabanı erişimi | ProductRepository |
| `[Component]` | Genel bileşen | AuditLogger |
| `[Security]` | Güvenlik | AuthenticationProvider |

---

## UML Sequence Diagram

Sistemdeki nesnelerin zaman içinde nasıl etkileştiğini gösteren UML davranışsal diagramıdır.

### Temel Elemanlar

| Eleman | Açıklama |
|--------|----------|
| **Lifeline** | Nesnenin yaşam süresi |
| **Actor** | Senaryoyu başlatan |
| **Activation Bar** | Nesnenin aktif olduğu süre |
| **Message** | Senkron çağrı |
| **Return** | Dönüş değeri |

### Mesaj Tipleri

| Tip | Sembol | Açıklama |
|-----|--------|----------|
| **Synchronous** | ─────────► | Cevap bekleyen çağrı |
| **Return** | - - - - - -► | Dönüş mesajı |
| **Asynchronous** | ────────>│ | Cevap beklemeyen çağrı |

### Combined Fragments

| Fragment | Anahtar Kelime | Anlamı |
|----------|----------------|--------|
| **Optional** | `opt` | Koşul doğruysa çalışır |
| **Alternative** | `alt` | If-else mantığı |
| **Loop** | `loop` | Tekrarlayan işlem |
| **Parallel** | `par` | Paralel işlemler |

---

# HW1 - Sistem Analizi

## 1. Vision & Objectives

OpenClinica'nın vizyonu klinik araştırma yönetimini demokratikleştirmektir. Sistem, kullanım kolaylığı ile düzenleyici sıkılığı birleştirerek, her büyüklükteki organizasyonun yüksek kaliteli, uyumlu araştırma yürütmesini sağlar.

### Core Mission

- **Accessibility:** Web tabanlı, özel altyapı gerektirmez
- **Affordability:** %60-80 maliyet düşüşü
- **Compliance:** FDA, HIPAA, GDPR uyumlu
- **Quality:** Enterprise seviyesinde veri bütünlüğü

### End-User Perspective

- **Clinical Sites:** Basit veri girişi, EHR entegrasyonu
- **Sponsors:** Gerçek zamanlı görünürlük, otomatik raporlar
- **Regulators:** Tam şeffaflık, denetim hazır

---

## 2. Domain Concepts & Vocabulary

### Core Entities

| Entity | Definition |
|--------|------------|
| Study | Klinik araştırma protokolü |
| Subject | Araştırmaya katılan birey |
| Study Subject | Subject'in bir çalışmaya kaydı |
| Site | Araştırmanın yapıldığı lokasyon |
| Study Event | Planlanan ziyaret veya değerlendirme |
| CRF | Case Report Form - veri toplama formu |
| Event CRF | Bir ziyarette doldurulan form örneği |
| Query | Veri kalitesi sorusu |
| Audit Trail | Tüm değişikliklerin değiştirilemez kaydı |

### Regulatory Standards

- **21 CFR Part 11:** FDA'nın elektronik kayıt gereksinimleri
- **CDISC ODM:** Veri değişimi için XML standardı
- **HIPAA/GDPR:** Gizlilik yasaları

---

## 3. System Capabilities & Use Cases

### 8 Capability Group

1. Study Design - CRF builder, validation rules
2. Subject Enrollment - Randomization, screening
3. Data Capture - Web formlar, real-time validation
4. Data Quality - Query workflow, audit trails
5. Monitoring - Dashboards, site metrics
6. Compliance - E-signatures, regulatory exports
7. Reporting - Custom reports, data exports
8. Integration - REST API, EHR bağlantısı

### Critical Use Cases

**UC-001: Subject Enrollment and Data Capture**
- Actor: Site Investigator
- Goal: Subject kaydı ve veri girişi
- Preconditions: Study aktif, investigator yetkili
- Main Flow: Enrollment → CRF completion → Validation → Signature
- Postconditions: Subject kayıtlı, veri doğrulanmış

**UC-002: Query Resolution Workflow**
- Actor: Data Manager, Site Investigator
- Goal: Veri tutarsızlıklarını çözme
- Main Flow: Query creation → Notification → Response → Review → Close
- Postconditions: Veri doğrulanmış veya düzeltilmiş

---

## 4. Context & Stakeholders

### Operating Context

1. Regulatory Tightening - Daha sıkı denetim
2. Digital Transformation - Kağıttan dijitale geçiş
3. Globalization - Çok uluslu çalışmalar
4. Cost Pressure - Bütçe kısıtlamaları
5. Interoperability Push - FHIR standardı

### Stakeholder Analysis

| Stakeholder | Role | Need | Çözülen Sorun |
|-------------|------|------|---------------|
| Pharma Sponsors | Fon sağlar | Maliyet kontrolü | %60 maliyet düşüşü |
| Site Investigators | Veri girer | Basit arayüz | %50 daha az veri girişi |
| Data Managers | Kalite sağlar | Query workflow | %30 daha hızlı database lock |
| Clinical Monitors | Denetler | Dashboard | %60 daha az site ziyareti |
| Regulators | Onay verir | Audit trail | Tam şeffaflık |

### Integration Patterns

- **Real-Time API:** RESTful, OAuth 2.0, JSON
- **Batch Import/Export:** HL7, SFTP, CDISC ODM
- **Manual Entry:** Fallback mekanizması

---

## 5. Quality Attributes

### Temel Kalite Özellikleri

**1. Data Integrity**
- Mechanism: Validation rules, state transitions, audit logging
- Trade-off: %5-10 processing overhead, %300-500 storage artışı

**2. Regulatory Compliance**
- Mechanism: Electronic signatures, immutable logs, 21 CFR Part 11
- Trade-off: Azaltılmış esneklik, katı workflow

**3. Security & Privacy**
- Mechanism: RBAC, TLS encryption, session management
- Trade-off: %5-10 performance overhead

**4. Availability & Reliability**
- Mechanism: Stateless UI, centralized logic, recoverable workflows
- Trade-off: Altyapı karmaşıklığı
- Target: %99.5 uptime

**5. Usability**
- Mechanism: Guided workflows, immediate feedback
- Trade-off: UI karmaşıklığı
- Target: 15 dakikada öğrenilebilir

**6. Scalability**
- Mechanism: Modular services, stateless interactions
- Trade-off: Mimari karmaşıklık
- Target: 1000 eşzamanlı kullanıcı

---

## 6. Product Roadmap

### 2025: Foundation Enhancement
- PostgreSQL 15 upgrade
- React-based UI modernization
- Enhanced FHIR support
- Mobile-responsive design

### 2026-2027: Transformation & Innovation
- Microservices architecture
- AI-powered data quality
- Real-time EHR integration
- Advanced analytics

### 2028: Global Leadership Vision
- Decentralized trials support
- Wearable device integration
- Blockchain audit trail
- Global regulatory harmonization

### Technology Evolution

| Katman | Şimdi | Hedef (2027-2028) |
|--------|-------|-------------------|
| Backend | Java 11, Spring 5.3 | Spring Boot 3.x, Microservices |
| Frontend | JSP, jQuery | React 18, PWA |
| Database | PostgreSQL 13 | PostgreSQL 15 + Elasticsearch |
| Infrastructure | VM/Bare metal | Kubernetes, Serverless |

---

# Diagram Detayları

## 1. Domain Model Diagramı

![OpenClinica Domain Model](images/uploaded_image_0_1767696560164.png)

### Hiyerarşik Yapı

```
Study
  └── Site
        └── StudySubject
              └── StudyEvent
                    └── EventCRF
                          └── ItemData
                                └── DiscrepancyNote
```

### Temel Entity'ler

**Study**
```
+studyId: Long
+name: String
+protocol: String
+startDate: Date
+endDate: Date
+status: StudyStatus
```

**StudySubject**
```
+studySubjectId: Long
+enrollmentDate: Date
+status: SubjectStatus
+label: String
```

**EventCRF**
```
+eventCRFId: Long
+completionDate: Date
+status: CRFStatus
+completedBy: String
```

### İlişki Örnekleri

| İlişki | Multiplicity | Anlamı |
|--------|--------------|--------|
| Study → Site | 1 - 0..* | Bir Study birden fazla Site'a sahip |
| Site → StudySubject | 1 - 0..* | Bir Site'da birden fazla Subject |
| EventCRF → ItemData | 1 - 1..* | Bir formda en az bir alan |

---

## 2. Use Case Diagramı

![OpenClinica Use Case Diagram](images/uploaded_image_1_1767696560164.png)

### Aktörler

| Aktör | Rol |
|-------|-----|
| Site Investigator | Veri girişi, subject kaydı |
| Study Coordinator | Scheduling, veri desteği |
| Study Subject | ePRO veri girişi |
| Data Manager | CRF tasarım, veri kalitesi |
| Clinical Monitor | Site performans izleme |
| EHR System | Veri import |

### Ana Use Case'ler

- Enroll Subject
- Enter Clinical Data
- Respond to Query
- Sign Off EventCRF
- Design & Configure CRFs
- Export Data for Analysis
- Monitor Site Performance

### İlişki Örnekleri

```
Enroll Subject ──<<triggers>>──> Generate Audit Trail
Enter Clinical Data ──<<includes>>──> Validate Data
Create Query ──<<extends>>──> Enter Clinical Data
```

---

## 3. C4 Context Diagramı

![OpenClinica C4 Context Diagram](images/uploaded_image_2_1767696560164.png)

### Kullanıcılar (Üstte)

- Pharmaceutical Sponsor
- Site Investigator
- Study Coordinator
- Data Manager
- Clinical Monitor
- Study Subject
- Regulatory Authority

### Dış Sistemler (Altta)

| Sistem | Protokol | Veri Tipi |
|--------|----------|-----------|
| EHR System | HL7/FHIR | Hasta verileri |
| Laboratory System | HL7 | Lab sonuçları |
| Statistical Software | CDISC ODM | Analiz verileri |
| Document Management | REST | Dökümanlar |
| Email/SMS Service | SMTP/API | Bildirimler |
| Randomization Service | SOAP/REST | Tedavi ataması |

---

# HW2 - Mimari Görünümler

## 7. Architectural Style

OpenClinica **Layered (Katmanlı) Mimari** kullanmaktadır.

### Katman Yapısı

```
┌─────────────────────────────────────┐
│         Presentation Layer          │
├─────────────────────────────────────┤
│         Application Layer           │
├─────────────────────────────────────┤
│           Domain Layer              │
├─────────────────────────────────────┤
│        Infrastructure Layer         │
└─────────────────────────────────────┘
```

### Katman Sorumlulukları

| Katman | Sorumluluk | Teknolojiler |
|--------|------------|--------------|
| Presentation | HTTP request, UI | JSP, REST controllers |
| Service | Business workflow | Spring Services |
| Domain | Entity, business rules | POJOs, validation |
| Persistence | Database access | Hibernate, JDBC |
| Integration | External systems | API clients, adapters |

### Faydaları

- Separation of Concerns
- Maintainability
- Testability
- Regulatory Compliance

---

## 8.1 Container View

![OpenClinica C4 Container Diagram](images/uploaded_image_2_1767698082875.jpg)

### Container'lar

**Web User Interface**
- Teknoloji: HTML/JavaScript/CSS
- Özellik: Stateless presentation

**Application Server**
- Teknoloji: Java, Spring, Hibernate
- Özellik: Centralized business logic

**Clinical Data Repository**
- Teknoloji: PostgreSQL/Oracle
- Özellik: Immutable audit logs

### Container İletişimi

```
User ──[HTTPS]──> Web UI ──[HTTP/REST]──> App Server ──[SQL]──> Database
                                                │
                                                ├──[REST/FHIR]──> EHR
                                                ├──[Batch]──> Lab System
                                                └──[ODM]──> Statistical Tools
```

---

## 8.2 Component View

![OpenClinica C4 Component Diagram](images/uploaded_image_3_1767698082875.jpg)

### Application Server Component'ları

**1. Authentication & Authorization**
- Role-based access control
- Session management

**2. Study & CRF Management**
- Study configuration
- CRF design ve versioning

**3. Data Entry & Validation**
- CRF data capture
- Real-time validation

**4. Discrepancy Management**
- Query workflow
- Response tracking

**5. Audit Trail**
- Immutable logging
- 21 CFR Part 11 compliance

**6. Electronic Signature**
- CRF completion signature
- Legal binding

**7. Reporting & Export**
- Dashboard data
- ODM/CSV export

### Component Bağımlılıkları

```
Web UI
   ├──> Discrepancy Management
   ├──> Data Entry & Validation
   │       ├──> Study & CRF Management
   │       ├──> Audit Trail
   │       └──> Electronic Signature
   └──> Reporting & Export
           └──> Clinical Data Repository
```

---

## 8.3 Connectors View

### Connector Envanteri

| From | To | Type | Sync/Async | Format |
|------|----|------|------------|--------|
| Web UI | App Server | HTTP/REST | Sync | JSON |
| App Server | Database | DB Connection | Sync | SQL |
| App Server | Lab Systems | Batch/File | Async | HL7 |
| App Server | External APIs | REST | Sync | JSON/XML |
| App Server | Email/SMS | Event-based | Async | Message |

### Connector Seçim Kriterleri

| Kriter | Sync REST | Async Batch | Event-based |
|--------|-----------|-------------|-------------|
| Real-time | ✓ | - | - |
| Cevap bekleme | ✓ | Eventual | - |
| Volume | Orta | Yüksek | Yüksek |
| Legacy sistem | - | ✓ | - |

---

## 8.4 Development View

### Kod Organizasyonu

```
OpenClinica/
├── web/                    (Presentation)
│   ├── controllers/
│   ├── views/
│   └── restful/
├── service/                (Service)
│   ├── StudyService
│   ├── SubjectService
│   └── CRFService
├── domain/                 (Domain)
│   ├── Study.java
│   ├── Subject.java
│   └── EventCRF.java
├── dao/                    (Persistence)
│   ├── StudyDAO
│   └── SubjectDAO
└── integration/            (Integration)
    ├── HL7Adapter
    └── FHIRClient
```

### Katman Kuralları

- Üst katman alt katmanı çağırır
- Alt katman üst katmanı bilmez
- Aynı seviye çağrı yapabilir
- Domain herkes tarafından kullanılır

---

## 8.5 Runtime (Dynamic) View

### UC-001: Subject Enrollment and Data Capture

![UC-001 Sequence Diagram](images/uploaded_image_4_1767698082875.jpg)

#### Ana Akış

1. Site Investigator → Web UI: Submit enrollment data
2. Web UI → Auth: Request authentication
3. Auth → Web UI: Authorization granted
4. Web UI → Study Management: Request study config
5. Study Management → Database: Read configuration
6. Study Management → Web UI: Config + subject ID
7. Site Investigator → Web UI: Submit CRF data
8. Web UI → Data Entry: Submit CRF data
9. Data Entry: Validate data
10. Data Entry → Database: Persist valid data
11. Data Entry → Audit Trail: Record submission
12. Audit Trail → Database: Persist audit record
13. [opt] Electronic Signature
14. Data Entry → Web UI: Confirmation
15. Web UI → Site Investigator: CRF completion confirmed

#### Önemli Noktalar

- Authentication her işlemden önce
- Validation sonra persist
- Audit her değişiklikte
- Signature opsiyonel

### UC-002: Query Resolution Workflow

#### Akış

```
Data Manager → Create Query → Database
    → Notify → Site Investigator
Site Investigator → Respond → Database
    → Audit Trail
Data Manager → Review & Close/Reopen
```

#### Query State Transitions

```
[New] → [Open] → [Answered] → [Closed]
          │           │
          │           └──(reject)──> [Open]
          └──(escalate)──> [Escalated]
```

---

## 9. Quality Attribute Satisfaction

### Mechanism - Trade-off Analizi

| Quality Attribute | Mechanism | Trade-off |
|-------------------|-----------|-----------|
| Data Integrity | Validation, state transitions, audit | Processing overhead |
| Compliance | E-signatures, immutable logs | Reduced flexibility |
| Security | RBAC, TLS encryption | Performance overhead |
| Availability | Stateless UI, centralized logic | Infrastructure complexity |
| Usability | Guided workflows, feedback | UI complexity |
| Scalability | Modular services, stateless | Architectural complexity |

### Detaylı Analiz

**Data Integrity**
- Validation rules → Anında kontrol
- State transitions → Draft → Complete → Locked
- Audit logging → Her değişiklik kaydı

**Regulatory Compliance**
- Electronic signatures → FDA 21 CFR Part 11
- Immutable logs → Değiştirilemez kayıt
- Access control → Granular permissions

**Security**
- RBAC → 15 farklı rol
- TLS → Şifreli iletişim
- Session timeout → 30 dakika
- Password policy → Karmaşıklık gereksinimleri

---

# HW3 - Planlanan

Bu bölüm HW3 tesliminden sonra eklenecektir.

Beklenen içerik:
- Deep Analysis (Scalability/Availability/Security/Interoperability)
- Empirical Analysis
- Architectural Change Proposal
- "As-Is" vs "To-Be" Diagrams

---

# Kaynaklar

## UML
- UML Diagrams - Visual Paradigm Guide
- PlantUML - Text-based UML

## C4 Model
- C4 Model Official Site
- Simon Brown's C4 Documentation

## OpenClinica
- OpenClinica GitHub Repository
- OpenClinica Official Documentation

---

# Yapılacaklar Listesi

## Kalan Projeler

### 1. Demonstration and Presentation (20%)
**Teslim Tarihi:** 31 Aralık 2025 (Online sunum)

#### Sunum İçeriği Hazırlığı
- [ ] Proje özeti slaytları (maksimum 15 slayt)
- [ ] Demo senaryosu hazırlama
- [ ] Mimari kararların gerekçeleri
- [ ] Quality attribute tatmin göstergeleri
- [ ] "As-Is" vs "To-Be" karşılaştırması
- [ ] Soru-cevap için hazırlık

#### Sunum Gereksinimleri
- [ ] 15-20 dakika sunum süresi
- [ ] Tüm ekip üyelerinin katılımı
- [ ] Teknik derinlik ve netlik
- [ ] Görsel malzemeler (diagramlar, grafikler)
- [ ] Demo veya prototip gösterimi

#### Teknik Kontrol
- [ ] Tüm diagramlar okunabilir ve tutarlı
- [ ] UML/C4 notasyonu standartlara uygun
- [ ] Mimari kararlar belgelenmiş
- [ ] Trade-off analizleri açık

---

### 2. Final Project Report (40%)
**Teslim Tarihi:** Final sınavı tarihinden 1 gün önce gece yarısı

#### Rapor Yapısı (Beklenen Bölümler)

**A. Executive Summary**
- [ ] Proje özeti (1 sayfa)
- [ ] Ana bulgular ve öneriler
- [ ] Mimari kararların özeti

**B. Vision & Context (HW1 içeriği güncellenmiş)**
- [ ] Vision & Objectives
- [ ] Domain Model ve açıklamaları
- [ ] Stakeholder Analysis
- [ ] Quality Attributes
- [ ] Product Roadmap

**C. Architecture Documentation (HW2 içeriği güncellenmiş)**
- [ ] Architectural Style açıklaması
- [ ] C4 Context Diagram + açıklama
- [ ] C4 Container Diagram + açıklama
- [ ] C4 Component Diagram + açıklama
- [ ] Sequence Diagrams (kritik senaryolar)
- [ ] Deployment View
- [ ] Development View

**D. Deep Analysis (HW3 içeriği)**
- [ ] Scalability Analysis
  - [ ] Current bottlenecks
  - [ ] Proposed solutions
  - [ ] Performance metrics
- [ ] Availability Analysis
  - [ ] Single points of failure
  - [ ] Redundancy strategies
  - [ ] Recovery mechanisms
- [ ] Security Analysis
  - [ ] Threat modeling
  - [ ] Security mechanisms
  - [ ] Compliance verification
- [ ] Interoperability Analysis
  - [ ] Integration patterns
  - [ ] Data exchange formats
  - [ ] API design

**E. Empirical Analysis**
- [ ] Source code analysis
- [ ] Metrics (LOC, complexity, coupling)
- [ ] Technical debt assessment
- [ ] Code quality insights

**F. Architectural Change Proposal**
- [ ] Current architecture ("As-Is")
- [ ] Proposed architecture ("To-Be")
- [ ] Migration strategy
- [ ] Impact analysis
- [ ] Cost-benefit analysis

**G. Conclusion**
- [ ] Ana bulgular özeti
- [ ] Öğrenilen dersler
- [ ] Gelecek öneriler

---

#### Değerlendirme Kriterleri Kontrol Listesi

**a. Yapı ve Organizasyon**
- [ ] Açık hedefler tanımlanmış
- [ ] Bölümler mantıklı şekilde organize edilmiş
- [ ] Doğal akış ve geçişler
- [ ] Güçlü sonuç bölümü

**b. Tutarlılık ve Akıcılık**
- [ ] Cümleler birbirini takip ediyor
- [ ] Paragraflar birbirini destekliyor
- [ ] Bölümler arası bağlantılar net
- [ ] Mesaj tutarlı

**c. Teknik Derinlik**
- [ ] Argümanlar teknik olarak sağlam
- [ ] Yeterli teknik detay mevcut
- [ ] Mimari kararlar gerekçelendirilmiş
- [ ] Trade-off'lar analiz edilmiş

**d. Dil ve Gramer**
- [ ] Gramer kontrol edildi
- [ ] Teknik terimler doğru kullanıldı
- [ ] Cümleler anlaşılır
- [ ] Akademik dil kullanıldı

**e. Diagram Standartları**
- [ ] UML notasyonu doğru kullanıldı
- [ ] C4 model seviyelerine uygun
- [ ] Tüm diagramlar etiketli
- [ ] Legend/açıklama mevcut
- [ ] Diagramlar metinle tutarlı

**f. Kaynak Referansları**
- [ ] Tüm kaynaklar belirtildi
- [ ] IEEE veya APA formatı kullanıldı
- [ ] Doğrudan alıntılar tırnak içinde
- [ ] Şekiller/tablolar kaynak belirtildi

**g. Özgünlük**
- [ ] Kendi analiz ve yorumlarımız mevcut
- [ ] Benzersiz yaklaşım gösterildi
- [ ] Kopyala-yapıştır yapılmadı
- [ ] Orijinal içgörüler sunuldu

**h. Bağımsız Okunabilirlik**
- [ ] Harici bilgiye ihtiyaç yok
- [ ] Tüm kavramlar açıklanmış
- [ ] Kısaltmalar tanımlanmış
- [ ] Bağlam yeterli

**i. Görsel Zenginlik**
- [ ] Anlamlı görseller kullanıldı
- [ ] Her bölümde ilgili diagram/grafik
- [ ] Infografikler bilgi veriyor
- [ ] Görseller yüksek kaliteli
- [ ] Görseller metinle uyumlu

---

#### Rapor Hazırlık Zaman Çizelgesi

**4 Hafta Kala**
- [ ] HW1 ve HW2 içerikleri gözden geçirildi
- [ ] HW3 analizi tamamlandı
- [ ] Eksik bölümler belirlendi

**3 Hafta Kala**
- [ ] Tüm diagramlar güncellendi
- [ ] Deep analysis bölümü yazıldı
- [ ] Empirical analysis tamamlandı
- [ ] Change proposal hazırlandı

**2 Hafta Kala**
- [ ] Taslak rapor tamamlandı
- [ ] Peer review yapıldı
- [ ] Geri bildirimler işlendi
- [ ] Görseller eklendi

**1 Hafta Kala**
- [ ] Final düzeltmeler yapıldı
- [ ] Gramer kontrolü
- [ ] Kaynak kontrolü
- [ ] Format kontrolü
- [ ] PDF oluşturuldu

**Son Gün**
- [ ] Son okuma yapıldı
- [ ] Tüm dosyalar kontrol edildi
- [ ] Yedek alındı
- [ ] Teslim edildi

---

#### Teknik Gereksinimler

**Dosya Formatı**
- [ ] PDF formatında
- [ ] Maksimum dosya boyutu: 20MB
- [ ] Tüm yazı tipleri gömülü
- [ ] Hyperlink'ler çalışıyor

**Sayfa Düzeni**
- [ ] A4 boyutu
- [ ] 2.5 cm margin
- [ ] 12pt font (Times New Roman veya Arial)
- [ ] 1.5 satır aralığı
- [ ] Sayfa numaraları

**Rapor Uzunluğu**
- [ ] Minimum 30 sayfa
- [ ] Maksimum 50 sayfa (ekler hariç)
- [ ] Executive summary: 1 sayfa
- [ ] Her ana bölüm: 4-6 sayfa

---

#### Son Kontrol Listesi

**İçerik**
- [ ] Tüm bölümler tamamlandı
- [ ] Diagramlar güncel ve doğru
- [ ] Analizler detaylı
- [ ] Öneriler pratik ve uygulanabilir

**Format**
- [ ] Kapak sayfası (proje adı, grup, tarih)
- [ ] İçindekiler tablosu
- [ ] Şekiller listesi
- [ ] Tablolar listesi
- [ ] Referanslar bölümü
- [ ] Ekler (varsa)

**Kalite**
- [ ] Gramer hatasız
- [ ] Teknik terimler tutarlı
- [ ] Görseller net ve okunabilir
- [ ] Kaynaklar doğru formatlanmış

**Teslim**
- [ ] Dosya adı: GrupH_SoftArch_FinalReport.pdf
- [ ] Yedek kopyalar alındı
- [ ] Zamanında teslim edildi
- [ ] Onay e-postası alındı

---

**Son güncelleme:** Ocak 2026
