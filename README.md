

<div align="center">

# 🛒 EazyDeals – Full Stack E-Commerce Website

### A Java-Based Online Shopping and Management Platform

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JSP](https://img.shields.io/badge/JSP-Web%20Development-007396?style=for-the-badge)
![Servlets](https://img.shields.io/badge/Jakarta-Servlets-E76F00?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Apache Tomcat](https://img.shields.io/badge/Apache%20Tomcat-10.1-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black)

**Full Stack Development • Database Management • E-Commerce • Session Management**

</div>

---

## 📌 Project Overview

EazyDeals is a full-stack e-commerce web application developed using Java, JSP, Jakarta Servlets, JDBC and MySQL. The application provides an online shopping experience for customers and a dedicated administration dashboard for managing products, categories, users and orders.

The project demonstrates end-to-end web application development, server-side programming, relational database integration, session-based authentication, CRUD operations and automated email notifications.

---

## 🚀 Key Features

### 👤 Customer Module

- **User Registration & Authentication:** Create accounts, log in and manage user sessions.
- **Product Browsing:** Explore products across multiple categories.
- **Search & Filtering:** Search for products and filter them by category.
- **Product Details:** View product descriptions, prices, discounts and availability.
- **Shopping Cart:** Add products, update quantities and remove items.
- **Wishlist Management:** Save and manage favorite products.
- **Buy Now:** Purchase products directly without adding them to the cart.
- **Checkout Management:** Manage delivery addresses and select payment options.
- **Order Tracking:** View order history and current order status.
- **Profile Management:** View and update personal account information.
- **Password Recovery:** Reset forgotten passwords using email-based OTP verification.

### 🛡️ Administrator Module

- **Admin Authentication:** Dedicated administrator login and session management.
- **Admin Dashboard:** Centralized management interface for store operations.
- **Product Management:** Add, update and delete products.
- **Category Management:** Create, modify and remove product categories.
- **Inventory Management:** Manage product quantities, prices and discounts.
- **Image Management:** Upload product and category images.
- **Order Management:** View customer orders and update order statuses.
- **User Management:** View and manage registered customer accounts.
- **Administrator Management:** Add and manage administrator accounts.

### 📧 Email Notification System

- Registration confirmation emails.
- Order confirmation notifications.
- Product shipping notifications.
- OTP verification for password recovery.

---

## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| Programming Language | Java 17 |
| Frontend | HTML5, CSS3, JavaScript, Bootstrap |
| Backend | Java, JSP, Jakarta Servlets |
| Database | MySQL 8 |
| Database Connectivity | JDBC |
| Application Server | Apache Tomcat 10.1 |
| Authentication | HTTP Session Management |
| Email Integration | Jakarta Mail, SMTP |
| Development Tools | Eclipse IDE, MySQL Workbench |
| Version Control | Git, GitHub |
| Architecture | Servlet-Based Architecture, DAO Pattern |

---

## 🏗️ Application Architecture

The application follows a layered architecture that separates the presentation layer, request processing, database operations and data models.

```mermaid
flowchart TD
    A[Customer / Administrator] --> B[Presentation Layer]
    B --> C[JSP, HTML, CSS, JavaScript]
    C --> D[Jakarta Servlets]
    D --> E[Data Access Objects - DAO]
    E --> F[JDBC]
    F --> G[(MySQL Database)]
    D --> H[Email Notification System]
    D --> I[HTTP Session Management]
```

### Architecture Components

| Layer | Responsibility |
|-------|---------------|
| Presentation Layer | User interface and JSP pages |
| Controller Layer | Request processing using Jakarta Servlets |
| Data Access Layer | Database operations using DAO classes |
| Entity Layer | Application data models |
| Helper Layer | Database connectivity and supporting utilities |
| Database Layer | Persistent data storage using MySQL |

---

## 📂 Project Structure

The main application components are organized as follows:

```text
EazyDeals/
│
├── src/main/java/
│   └── com/eazydeals/
│       ├── dao/
│       ├── entities/
│       ├── helper/
│       │   └── ConnectionProvider.java
│       └── servlets/
│           ├── RegisterServlet.java
│           ├── LoginServlet.java
│           ├── LogoutServlet.java
│           ├── AddOperationServlet.java
│           ├── AddToCartServlet.java
│           ├── CartOperationServlet.java
│           ├── WishlistServlet.java
│           ├── OrderOperationServlet.java
│           ├── UpdateOrderServlet.java
│           └── ChangePasswordServlet.java
│
├── src/main/webapp/
│   ├── Components/
│   ├── Images/
│   ├── Product_imgs/
│   ├── WEB-INF/
│   │   └── web.xml
│   ├── index.jsp
│   └── admin.jsp
│
├── eazydeals_maven.sql
└── README.md
```

---

## 🗄️ Database Design

The application uses MySQL to manage customer information, products, categories, shopping carts, wishlists and order records.

| Table | Description |
|-------|-------------|
| `user` | Customer accounts and profile information |
| `admin` | Administrator account information |
| `category` | Product categories |
| `product` | Product details, pricing, discounts and inventory |
| `cart` | Customer shopping cart items |
| `wishlist` | Customer favorite products |
| `order` | Customer order information and status |
| `ordered_product` | Individual products associated with orders |

### Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ CART : owns
    USER ||--o{ WISHLIST : maintains
    USER ||--o{ ORDER : places
    CATEGORY ||--o{ PRODUCT : contains
    PRODUCT ||--o{ CART : included_in
    PRODUCT ||--o{ WISHLIST : saved_in
    ORDER ||--o{ ORDERED_PRODUCT : contains
```

---

## 📸 Application Screenshots

### 🏠 Home Page

<img width="100%" alt="EazyDeals Home Page" src="https://github.com/user-attachments/assets/6303e3a3-7436-4e55-a17b-6bef6e76ee30" />

### 👤 Customer Storefront

<img width="100%" alt="Customer Storefront" src="https://github.com/user-attachments/assets/ee6fb5f0-29a3-4d7e-8e2e-bf46032f8f2c" />

### 📱 Product Categories

<img width="100%" alt="Product Categories" src="https://github.com/user-attachments/assets/dd1b7e88-9d92-4cd1-8ae0-ec16eb0a9c0e" />

### 🛒 Shopping Cart

<img width="100%" alt="Shopping Cart" src="https://github.com/user-attachments/assets/118f492f-497e-4755-8d20-8bb2482046eb" />

### 📍 Checkout & Delivery Address

<img width="100%" alt="Checkout Page" src="https://github.com/user-attachments/assets/9067f711-cc2f-4fad-9441-97e5a0d5cb0c" />

### 📦 Order Confirmation

<img width="100%" alt="Order Confirmation" src="https://github.com/user-attachments/assets/deac39fd-1f56-4342-878a-682edc7e57df" />

### 📧 Email Notification

<img width="100%" alt="Order Confirmation Email" src="https://github.com/user-attachments/assets/a400d4b7-527c-43fe-bcd1-0359eb4bc6c4" />

### 🖥️ Additional Application Screens

<img width="100%" alt="Application Screenshot" src="https://github.com/user-attachments/assets/bf02f4bc-9a07-44d1-bf79-e4f8d4c9bf40" />

<img width="100%" alt="Application Screenshot" src="https://github.com/user-attachments/assets/af18bfd9-427f-410e-a348-ea8a8020265f" />

---

## ⚙️ Installation & Setup

### Prerequisites

- Java Development Kit (JDK 17)
- Eclipse IDE for Enterprise Java and Web Developers
- Apache Tomcat 10.1
- MySQL Server 8
- MySQL Workbench
- MySQL Connector/J
- Jakarta Mail and Jakarta Activation libraries
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/gsanjana10/E-Commerce-Website.git
```

### 2. Import the Project

- Open Eclipse IDE.
- Navigate to File → Import → Existing Projects into Workspace.
- Select the cloned project directory.
- Configure Java 17 and Apache Tomcat 10.1.
- Resolve the required JDBC, Jakarta Mail and Jakarta Activation dependencies.

### 3. Configure the Database

- Open MySQL Workbench.
- Import the `eazydeals_maven.sql` database script.
- Ensure the `eazydeals` database is created.
- Remove or replace sample account data before using the application.

### 4. Configure Database Connectivity

Navigate to:

```text
src/main/java/com/eazydeals/helper/ConnectionProvider.java
```

Configure the database URL, username and password according to your local MySQL environment.

```java
String url = "jdbc:mysql://localhost:3306/eazydeals";
String username = System.getenv("DB_USERNAME");
String password = System.getenv("DB_PASSWORD");

Connection connection =
    DriverManager.getConnection(url, username, password);
```

Set the required environment variables before starting the server. This example illustrates a recommended configuration improvement.

### 5. Configure Email Services

- Configure the SMTP settings used by the email notification functionality.
- Use environment variables or a local configuration file for email credentials.
- Do not commit real credentials to GitHub.

### 6. Run the Application

- Configure Apache Tomcat in Eclipse.
- Right-click the project.
- Select Run As → Run on Server.
- Open the application in your browser.

```text
http://localhost:8080/EazyDeals/
```

The URL may vary depending on your server port and context path.

---

## 🔄 Application Workflow

```mermaid
flowchart TD
    A[User Registration / Login] --> B[Browse Products]
    B --> C[View Product Details]
    C --> D[Add to Cart]
    C --> E[Buy Now]
    D --> F[Checkout]
    E --> F
    F --> G[Delivery Address]
    G --> H[Payment Option]
    H --> I[Place Order]
    I --> J[Order Confirmation]
    J --> K[Email Notification]
    K --> L[Order Status Updates]
```

---

## 💳 Payment Integration

The application includes a demonstration checkout and payment interface.

- Cash on Delivery option.
- Demonstration online payment option.
- Order confirmation and status management.

**Note:** A live payment gateway is not integrated. The online payment interface is intended for demonstration and educational purposes only. Do not enter real payment card information.

---

## 🔐 Authentication & Security

The application includes:

- Session-based user authentication.
- Separate customer and administrator login modules.
- Session validation on the administrator dashboard.
- Email-based OTP password recovery.
- Unique email and phone number constraints in the database.
- Product discount validation.

Before production deployment, additional security improvements are required, including password hashing, comprehensive authorization checks, secure credential management and CSRF protection.

---

## 💡 Technical Concepts Demonstrated

- Object-Oriented Programming (OOP)
- Full Stack Web Development
- Java Enterprise Web Development
- Client-Server Architecture
- Data Access Object (DAO) Pattern
- JDBC Database Connectivity
- Relational Database Management
- CRUD Operations
- HTTP Request and Response Handling
- Session Management
- Form Handling and Validation
- Multipart File Uploads
- Email Service Integration
- Exception Handling
- Git Version Control

---

## 🔮 Future Enhancements

- Spring Boot migration.
- RESTful API development.
- React.js frontend integration.
- Password hashing using BCrypt.
- Role-based access control improvements.
- Live payment gateway integration.
- Advanced product search and pagination.
- Product ratings and customer reviews.
- Database connection pooling.
- Automated unit and integration testing.
- Docker containerization.
- CI/CD pipeline integration.
- Cloud deployment using AWS.

---

## 👩‍💻 Developer

<div align="center">

### Gampala Sanjana

**Computer Science & Engineering Graduate | Aspiring Software Engineer**

Passionate about Software Engineering, Java Full Stack Development and building functional, reliable and user-friendly applications.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/gsanjana10)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gampala-sanjana/)
[![Portfolio](https://img.shields.io/badge/Portfolio-6366F1?style=for-the-badge&logo=googlechrome&logoColor=white)](https://gampala-sanjana-port-w4hp.bolt.host)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gsanjana319@gmail.com)

---

⭐ If you find this project useful, consider giving this repository a star!

**Learn • Build • Innovate • Grow**

</div>
