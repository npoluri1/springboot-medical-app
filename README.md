<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:11998E,100:38EF7D&height=200&section=header&text=Medical%20Register&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Secure%20Medical%20Records%20with%20Spring%20Boot%20%E2%80%A2%20OAuth%202.0%20%E2%80%A2%20Full%20Audit%20Trail&descAlignY=60&descSize=18" width="100%"/>

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![OAuth2](https://img.shields.io/badge/OAuth_2.0-EB5424?style=for-the-badge&logo=auth0&logoColor=white)
![H2](https://img.shields.io/badge/H2_Database-004088?style=for-the-badge)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

**A clean, secure patient-records system: REST API + web UI, role-based access and an audit log for every action.**

⭐ **If this helps you learn Spring Boot security, please give it a star!** ⭐

</div>

---

## ✨ Features

- 🩺 **Medical records CRUD**: name, age and medical history, with **soft delete** (records are flagged, never lost)
- 🔐 **OAuth 2.0 login** with role-based access: admin (full access) and user (restricted)
- 🧾 **Audit trail**: every create, read, update and delete is logged with user, action, time and record ID, in its own table
- 🪵 **Aspect-oriented logging** (LoggingAspect) for services and controllers
- 🌐 **REST API** and a **server-rendered web UI** (Thymeleaf templates)
- 🧪 **Tests**: Mockito unit tests for services and integration tests for controllers, security and auditing
- 🚀 **CI/CD** with GitHub Actions
- 🗄️ **H2 in-memory database** for development; swap in any relational database for production (LDAP-ready design)

## 🌐 Endpoints

**REST API**

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/medical-records | List records |
| GET | /api/medical-records/{id} | Get one record |
| POST | /api/medical-records | Create a record |
| PUT | /api/medical-records/{id} | Update a record |

**Web UI**

| Path | Page |
|---|---|
| / | Home: record list |
| /add · /edit/{id} | Record form |
| /save · /delete/{id} | Save / soft-delete |
| /logout | Sign out |

## ⚡ Quick Start

~~~bash
git clone https://github.com/npoluri1/springboot-medical-app.git
cd springboot-medical-app

./mvnw spring-boot:run      # or: mvn spring-boot:run
~~~

Open **http://localhost:8080**. Configure your OAuth 2.0 client in src/main/resources/application.properties.

Run the tests: ./mvnw test

## 🏗️ Architecture

~~~
Browser / API client
      │  OAuth 2.0 (Spring Security)
      ▼
Controllers ──► MedicalRecordService ──► MedicalRecordRepository ──► H2 / RDBMS
      │                 │
      └──── LoggingAspect + AuditService ──► AuditLogRepository (audit table)
~~~

## 📁 Project Structure

~~~
src/main/java/com/example/
├── controller/   # Home, MedicalRecord (REST), Logout, Error
├── service/      # MedicalRecordService, AuditService
├── repository/   # MedicalRecord, AuditLog
├── model/        # MedicalRecord, AuditLog
├── config/       # SecurityConfig, OAuth2ClientConfig
└── audit/        # LoggingAspect
src/main/resources/templates/   # home, index, form, error
~~~

See the [Design Brief](DesignBrief.md) for the full design.

<div align="center">

Made with ❤️ by [npoluri1](https://github.com/npoluri1)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:38EF7D,100:11998E&height=100&section=footer" width="100%"/>

</div>
