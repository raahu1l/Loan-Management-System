<div align="center">

# 💳 Loan Management System

**Add, track, manage, and analyze loans from one responsive web app**

[![Java](https://img.shields.io/badge/Java-Backend-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap%205-Frontend-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Chart.js](https://img.shields.io/badge/Chart.js-Analytics-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)
[![Tomcat](https://img.shields.io/badge/Apache%20Tomcat-Server-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black)](https://tomcat.apache.org/)

</div>

---

## 📖 Description
A web-based Loan Management System built with Java, JSP, Servlets, JDBC, and MySQL. It lets a lender add loans, record payments, calculate EMIs, and view reports and charts through a responsive Bootstrap interface.

## 🖥️ Screenshots

| Dashboard | Add Loan |
|-----------|----------|
| ![Dashboard](./screenshots/dashboard.png) | ![Add Loan](./screenshots/addLoan.png) |

| Loan Management | Reports & Analytics |
|----------------|---------------------|
| ![Loan Management](./screenshots/Loans.png) | ![Reports](./screenshots/Reports.png) |

| Loan Overview | EMI Calculator |
|---------------|----------------|
| ![Loan Overview](./screenshots/LoanOverview.png) | ![EMI Calculator](./screenshots/LoanSummary.png) |

| Payment |
|---------|
| ![Payment](./screenshots/Payment.png) |

## ❗ Problem
Tracking loans in notebooks or spreadsheets makes it hard to see who owes what, which loans are active, and how much is still outstanding. This system keeps every loan, payment, and balance in one database, with charts that show the overall picture.

## 📱 Features
- **Dashboard:** loan statistics, active loans, revenue overview, and charts
- **Loan records:** add, view, search, filter, activate, close, and delete loans
- **Loan overview:** detailed loan info with EMI summary and outstanding balance
- **Payments:** record payments and update the remaining balance automatically
- **EMI calculator:** monthly EMI, interest breakdown, and total repayment
- **Reports and analytics:** loan distribution, revenue insights, and status analysis
- **Responsive UI:** works on desktop and mobile

## 🧠 How It Works
1. Add a loan with customer and loan details (validated before saving).
2. The loan is stored in MySQL through JDBC and shows up on the dashboard and in the loan list.
3. Record payments against the loan; the outstanding balance updates.
4. Use the EMI calculator, loan overview, and reports to review repayments and overall performance.

## 🛠️ Tech Stack
| Layer | Technology |
|------|-----------|
| Frontend | JSP, Bootstrap 5, Chart.js |
| Backend | Java, Servlets, JDBC |
| Database | MySQL |
| Server | Apache Tomcat |
| Deployment | Local (Tomcat) |

## 🏗️ Architecture
```
Loan-Management-System/
├── src/main/java/      # Servlets and JDBC data access
├── src/main/webapp/    # JSP pages, CSS, JS
├── screenshots/        # README images
├── loanman.sql         # Database schema
└── pom.xml             # Maven config (only if the project uses Maven)
```

## 🚀 Getting Started

### Prerequisites
- JDK 8+
- Apache Tomcat
- MySQL
- Eclipse or IntelliJ IDEA

### Setup
```bash
git clone https://github.com/raahu1l/Loan-Management-System.git
cd Loan-Management-System
```
1. Import the project into Eclipse or IntelliJ IDEA.
2. Add Apache Tomcat as a server in your IDE.
3. Create a MySQL database and import the schema:
```bash
mysql -u root -p loan_management < loanman.sql
```
4. Set your database credentials (see below).
5. Deploy the project on Tomcat and open:
```
http://localhost:8080/Loan-Management-System
```

### Database Configuration
Update the credentials in `DBConnection.java`:
```java
private static final String URL = "jdbc:mysql://localhost:3306/loan_management";
private static final String USER = "root";
private static final String PASSWORD = "your_password";
```

## 📄 License
MIT

---

## 👨‍💻 Author

**Rahul Walawalkar**

GitHub: [@raahu1l](https://github.com/raahu1l)

Developed with curiosity, continuous learning, and the assistance of AI tools throughout implementation and debugging.

Thanks for stopping by! I hope you enjoy exploring this project as much as I enjoyed building it.

⭐ If you like this project or find it useful, consider giving it a star!