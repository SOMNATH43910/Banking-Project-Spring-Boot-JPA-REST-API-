<div align="center">

<!-- ANIMATED HEADER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,30:1a3a4a,60:1e5f74,100:133b5c&height=300&section=header&text=Banking%20Project&fontSize=90&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Secure%20RESTful%20Banking%20System%20with%20Spring%20Boot&descAlignY=58&descSize=22&descColor=a8d8ea"/>

<!-- TYPING ANIMATION -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=00D9FF&center=true&vCenter=true&multiline=false&width=750&height=50&lines=🏦+Secure+RESTful+Banking+System;💰+Deposit+%2F+Withdraw+%2F+Transfer+APIs;📜+Transaction+History+%26+Statements;🗄️+Spring+Boot+%2B+MySQL+%2F+H2+DB;🚀+Built+by+Somnath+Rana" alt="Typing SVG" />

<br/>

<!-- BADGES -->
<p>
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=0d1117"/>
  <img src="https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge&logo=semver&logoColor=white&labelColor=0d1117"/>
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge&logo=opensourceinitiative&logoColor=white&labelColor=0d1117"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-ff69b4?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117"/>
</p>

</div>

---

## <img src="https://media2.giphy.com/media/QssGEmpkyEOhBCb7e1/giphy.gif?cid=ecf05e47a0n3gi1bfqntqmob8g9aid1oyj2wr3ds3mg700bl&rid=giphy.gif" width="28"> Tech Stack

<div align="center">

<table>
<tr>
  <td align="center" width="130">
    <img src="https://skillicons.dev/icons?i=spring" width="48" height="48" alt="Spring Boot"/><br/>
    <sub><b>Spring Boot</b></sub>
  </td>
  <td align="center" width="130">
    <img src="https://skillicons.dev/icons?i=java" width="48" height="48" alt="Java"/><br/>
    <sub><b>Java 17</b></sub>
  </td>
  <td align="center" width="130">
    <img src="https://skillicons.dev/icons?i=mysql" width="48" height="48" alt="MySQL"/><br/>
    <sub><b>MySQL</b></sub>
  </td>
  <td align="center" width="130">
    <img src="https://skillicons.dev/icons?i=hibernate" width="48" height="48" alt="JPA"/><br/>
    <sub><b>Spring JPA</b></sub>
  </td>
  <td align="center" width="130">
    <img src="https://skillicons.dev/icons?i=maven" width="48" height="48" alt="Maven"/><br/>
    <sub><b>Maven</b></sub>
  </td>
  <td align="center" width="130">
    <img src="https://skillicons.dev/icons?i=postman" width="48" height="48" alt="Postman"/><br/>
    <sub><b>Postman</b></sub>
  </td>
</tr>
</table>

<br/>

![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white)
![H2](https://img.shields.io/badge/H2_DB-In--Memory-blue?style=flat-square&logo=databricks&logoColor=white)
![JPA](https://img.shields.io/badge/Spring_Data_JPA-ORM-6DB33F?style=flat-square&logo=spring&logoColor=white)
![REST](https://img.shields.io/badge/REST-API-FF6B35?style=flat-square&logo=fastapi&logoColor=white)

</div>

---

## 🚀 Project Overview

> **Banking Project** is a **production-style RESTful Banking System** built with Spring Boot — engineered for clean architecture, secure transactions, and scalable API design.

<div align="center">

| 🎯 Feature | 💡 Tech Used | ✅ Status |
|:---|:---|:---:|
| Create Bank Account | Spring Boot REST API | ✅ Done |
| Deposit / Withdraw | Service Layer Logic | ✅ Done |
| Fund Transfer | Transactional Methods | ✅ Done |
| Transaction History | Spring Data JPA Query | ✅ Done |
| Balance Check | REST GET Endpoint | ✅ Done |
| Database Support | MySQL + H2 (In-Memory) | ✅ Done |

</div>

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────┐
│              🌐 REST Client (Postman / Browser)          │
└────────────────────────┬────────────────────────────────┘
                         │  HTTP Requests
                         ▼
┌─────────────────────────────────────────────────────────┐
│              🟢 Spring Boot Application                  │
│  ┌──────────────────────────────────────────────────┐   │
│  │       Controller Layer  (/api/bank/*)             │   │
│  │         BankController.java                       │   │
│  └──────────────────────┬───────────────────────────┘   │
│                         ▼                                │
│  ┌──────────────────────────────────────────────────┐   │
│  │       Service Layer  (Business Logic)             │   │
│  │         BankService.java                          │   │
│  └──────────────────────┬───────────────────────────┘   │
│                         ▼                                │
│  ┌──────────────────────────────────────────────────┐   │
│  │       Repository Layer (Spring Data JPA)          │   │
│  │  BankAccountRepository  +  TransactionRepository  │   │
│  └──────────────────────┬───────────────────────────┘   │
└───────────────────────────────────────────────────── ───┘
                          │
                          ▼
          ┌───────────────────────────────┐
          │  🗄️ MySQL / H2 Database       │
          │  bank_account + transaction   │
          └───────────────────────────────┘
```

---

## 🔗 API Endpoints

<div align="center">

| ⚡ Method | 🌐 Endpoint | 📋 Description |
|:---:|:---|:---|
| `POST` | `/create` | 🏦 Create New Account |
| `POST` | `/deposit/{id}/{amt}` | 💰 Deposit Money |
| `POST` | `/withdraw/{id}/{amt}` | 🏧 Withdraw Money |
| `POST` | `/transfer/{from}/{to}/{amt}` | 🔄 Transfer Funds |
| `GET` | `/balance/{id}` | 💳 Check Balance |
| `GET` | `/statement/{id}` | 📜 Transaction History |

</div>

> 👉 **Base URL:** `http://localhost:8080/api/bank`

---

## ⚙️ Setup & Run

<details>
<summary><b>🚀 Click to expand setup guide</b></summary>

<br/>

**1️⃣ Clone the Repository**
```bash
git clone https://github.com/SOMNATH43910/Banking_PROJECT.git
cd Banking_PROJECT
```

**2️⃣ Configure Database**

> ✅ For **H2 (In-Memory)** → No setup required, runs out of the box!

> 🗄️ For **MySQL** → Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/bank_db
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
```

**3️⃣ Run the Application**
```bash
mvn spring-boot:run
```

</details>

---

## 🧪 Postman Testing

<div align="center">

[![Postman Collection](https://img.shields.io/badge/Postman-Import%20Collection-FF6C37?style=for-the-badge&logo=postman&logoColor=white)](https://x-space-1228.postman.co/workspace/10cb7320-18c2-42a7-ad35-ac362fa90ab8/collection/38637976-0490cd9f-957b-4253-93b5-e9501ed127b6?action=share&source=copy-link&creator=38637976)

</div>

📥 Click the badge above to import & test all APIs directly in Postman.

---

## 📊 Sample Data

```sql
INSERT INTO bank_account (id, account_holder, balance)
VALUES (1, 'Somnath Rana', 10000);

INSERT INTO bank_account (id, account_holder, balance)
VALUES (2, 'Rahul Verma', 5000);
```

---

## 📁 Project Structure

```
Banking_PROJECT/
│
├── 📂 src/main/java/
│   └── 📂 com/banking/
│       ├── 📂 controller/
│       │   └── BankController.java        # REST Endpoints
│       ├── 📂 model/
│       │   ├── BankAccount.java           # Account Entity
│       │   └── Transaction.java           # Transaction Entity
│       ├── 📂 repository/
│       │   ├── BankAccountRepository.java # DAO Layer
│       │   └── TransactionRepository.java
│       ├── 📂 service/
│       │   └── BankService.java           # Business Logic
│       └── BankingProjectApplication.java # Main Entry Point
│
├── 📂 src/main/resources/
│   ├── application.properties             # DB Config
│   └── data.sql                           # Initial Seed Data
│
└── 📄 pom.xml
```

---

## 🚀 Future Enhancements

- [ ] 🔐 **JWT Authentication** — Stateless token-based security
- [ ] 🏦 **Multiple Account Types** — Savings / Current / Fixed Deposit
- [ ] 📑 **Pagination** — For large transaction statement history
- [ ] 📤 **Export Transactions** — PDF / Excel download support
- [ ] 🐳 **Docker Deployment** — Containerized production setup
- [ ] 🔄 **CI/CD Pipeline** — GitHub Actions automation

---

## 👨‍💻 Developed By

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=0,2,2,5,30&height=1&width=100%"/>

<br/>

### **Somnath Rana**
#### Java Backend Developer | Spring Boot | REST APIs

![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/-Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![REST APIs](https://img.shields.io/badge/-REST_APIs-FF6B35?style=flat-square&logo=fastapi&logoColor=white)
![System_Design](https://img.shields.io/badge/-System_Design-1a1a2e?style=flat-square&logo=databricks&logoColor=white)

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Somnath%20Rana-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/somnath7/)
[![GitHub](https://img.shields.io/badge/GitHub-SOMNATH43910-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SOMNATH43910)

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:133b5c,50:1e5f74,100:0f2027&height=120&section=footer&animation=fadeIn"/>

**⭐ If you found this project helpful, please give it a star!**

<img src="https://komarev.com/ghpvc/?username=SOMNATH43910-banking&label=Profile+Views&color=00d9ff&style=flat-square" alt="Profile Views"/>

</div>
