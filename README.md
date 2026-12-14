# 🗳️ VotingBank: Online Voting & Election Management System

A secure REST API for running online elections: user registration and login, election and candidate management, and one-person-one-vote ballot casting.

![Java](https://img.shields.io/badge/Java%2017-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security%20%2B%20JWT-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

## ✨ Features

- **Authentication**: sign-up and login secured with Spring Security and JWT tokens
- **Elections**: create and manage elections
- **Candidates**: register candidates for an election
- **Voting**: cast votes through the API, with request validation
- **Clean error handling**: a global exception handler returns consistent API errors
- **Two database modes**: in-memory H2 for development, PostgreSQL for production

## 🏗️ Architecture

```
Client ──► REST Controllers (Auth · User · Election · Candidate · Vote)
               │
               ▼
          Services & DTOs  ──►  Spring Security (JWT filter)
               │
               ▼
          Spring Data JPA  ──►  H2 (dev) / PostgreSQL (prod)
```

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot (Web, Data JPA, Validation) |
| Security | Spring Security, JWT (jjwt) |
| Database | PostgreSQL, H2 |
| Build | Maven |
| Other | Lombok, Hibernate |

## 🚀 Quick start

```bash
git clone https://github.com/LuckyKrishnani/Voting_App.git
cd Voting_App/backend
./mvnw spring-boot:run
```

The API starts on `http://localhost:8081` using the in-memory H2 database.

## 📚 Documentation

- [User guide and setup](backend/README.md)
- [API usage guide](backend/API_USAGE_GUIDE.md)
- [Database setup (PostgreSQL)](backend/DATABASE_SETUP.md)
- [Test results](backend/TEST_RESULTS.md)
- [Project structure](PROJECT_STRUCTURE.md)

## 👤 Author

**Lucky Soni** · [LinkedIn](https://www.linkedin.com/in/lucky-soni-ai) · [GitHub](https://github.com/LuckyKrishnani)
