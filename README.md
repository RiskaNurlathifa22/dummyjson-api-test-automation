# DummyJSON API Test Automation

Automated functional and regression API testing suite targeting the [DummyJSON](https://dummyjson.com) REST API. This repository demonstrates two complementary approaches to API quality assurance: code-based regression testing with **Java + REST Assured** and collection-driven CLI testing with **Postman + Newman**.

---

## Tech Stack

| Component | Tools & Frameworks |
| :--- | :--- |
| **Code-Based API Testing** | Java, REST Assured, JUnit 5, Hamcrest, Maven |
| **Collection & CLI Testing** | Postman, Newman (`cli`, `json`, `htmlextra` reporters) |
| **Target System** | DummyJSON REST API (`https://dummyjson.com`) |
| **CI/CD & Version Control** | Git, GitHub, Jenkins-ready CLI execution |

---

## Repository Structure

```text
dummyjson-api-test-automation/
├── postman-newman/
│   ├── API_DummyJSON.postman_collection.json
│   └── dummyJSON-env.postman_environment.json
├── rest-assured-demo/
│   ├── pom.xml
│   └── src/
│       └── test/
│           └── java/
│               └── ProductApiRegressionTest.java
├── .gitignore
└── README.md

```


## Test Coverage & Scenarios

### 1. Postman & Newman Collection (`postman-newman/`)

Covers end-to-end authentication flow, dynamic token chaining (`{{token}}`), and positive/negative functional checks:

| Request | Method & Endpoint | Scenario Type | Expected Result |
| --- | --- | --- | --- |
| **Login User** | `POST /user/login` | Positive | `200 OK`, returns `accessToken` saved to environment |
| **Login User with Invalid Password** | `POST /user/login` | Negative | `400 Bad Request` |
| **Get Product** | `GET /products` | Positive | `200 OK`, product list contains at least 2 items |
| **Add Product to Cart** | `POST /carts/add` | Positive | `201 Created`, response matches expected product IDs |
| **Add Product to Cart with Invalid User ID** | `POST /carts/add` | Negative | `404 Not Found` |

### 2. REST Assured Regression Suite (`rest-assured-demo/`)
Validates product endpoints (`ProductApiRegressionTest.java`) using **REST Assured**, **JUnit 5** (`@BeforeAll`, `@Test`, `@DisplayName`), and **Hamcrest** matchers:

| Test Case | Method & Endpoint | Assertions Covered |
| :--- | :--- | :--- |
| **Get Product by ID** | `GET /products/1` | Status `200`, `id == 1`, `title` non-empty, `category == "beauty"`, header `Content-Type` includes `application/json`, response time less than `2000 ms` |
| **Add Product** | `POST /products/add` | Status `201`, `title == "Test Product"`, `description` contains `"regression"`, `price == 123`, `id > 0`, response time less than `3000 ms` |

---

## How to Run Locally

### Prerequisites

* **Java JDK 25** and **Apache Maven** (for REST Assured tests)
* **Node.js** and **Newman** (`npm install -g newman newman-reporter-htmlextra`) (for Postman CLI tests)

### Run REST Assured Tests (Maven)

```bash
cd rest-assured-demo
mvn test

```

### Run Postman Collection via Newman

```bash
cd postman-newman
newman run API_DummyJSON.postman_collection.json -e dummyJSON-env.postman_environment.json -r cli,htmlextra --reporter-htmlextra-export report.html

```

