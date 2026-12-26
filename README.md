# Olist Brazilian E-commerce (springboot/kotlin API Servive)
![status](https://img.shields.io/badge/status-complete-brightgreen)

[//]: # (> 🚧 **Deployment Status:**  )

[//]: # (> <a href="https://olist-service.onrender.com" target="_blank">)

[//]: # (👉 First deployed on Render ***Health Check***)

[//]: # (</a>)

[//]: # (<br>)

[//]: # (This project is currently ***in progress*** and being prepared for the next deployment phase on AWS.)

---

## 📌 Overview 

**Olist Service** is a springboot+kotlin microservice project that has been migrated into a   <a  href="https://github.com/Thiraporn/SpringBoot_AuthenWithJWTs" target="_blank">  Spring Boot Security + JWT  </a>  to improve backend development skills, particularly in **microservice integration and service-to-service communication practices**.

The service is part of a <a href="https://github.com/Thiraporn/olist_e_commerce" target="_blank"> Olist e-commerce analytics project </a>,  which focuses on data analysis and insights derived from the same dataset.

This project leverages the
<a href="https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce" target="_blank">
Olist Brazilian E-commerce Dataset
</a>
,which provides valuable data for learning, system design, and backend architecture practice. 

---

## 📐 Overall Architecture
Illustrates the overall system architecture, deployment environment, microservices, shared libraries, and databases.

![High-Level Architecture](documents/images/high-level-architecture.png)


---

## 🛠 Tech Stack

- Java 17 
- Spring Boot 3.5.13
- Spring Security
- JWT Authentication
- PostgreSQL
- Maven  
- REST API
- Microservice Architecture
- JUnit5
- Mockito 5.4.0 
- Neon (Free-tier PostgreSQL Database)
- Render (Free-tier Deployment)

> *Additional technologies used for deployment and demo on AWS*

- AWS EC2
- Docker
- Docker Hub
- Jenkins CI/CD Pipeline
- GitHub Actions


---
## 📦 Common Libraries

This project integrates a shared library to centralize reusable components and ensure consistency across services.
👉 
<a href="https://github.com/Thiraporn/common-libs"> Common Libs</a>

---
## 📄 Notes 

This project focuses on:

- Real-world backend system design
- Secure authentication flow using JWT
- Clean and scalable architecture
- Preparation for microservice-based systems

  

---

## 🚧 Ongoing Improvements


- Software
  <a href="https://github.com/Thiraporn/Development-Documents/tree/main/documents" target="_blank">
  Development Documentation
  </a>

---
## 🚀 Version 

## `1.0.1-SNAPSHOT` → Initial Release
- Initial Spring Boot project setup
- Integrated authentication-service plugin

## `1.0.0` → Features
**Branch:** `v1.0-enable-kotlin`  
**Release Date:** 07/07/2026 – 7:00 PM

- Upgraded project to Kotlin
- Added basic Revenue Analytics Dashboard
- Added basic Customer Analytics Dashboard
- Added basic Delivery Analytics Dashboard
- Added basic Sales Analytics Dashboard
- Added basic Seller and Product Analytics Dashboard

## `1.0.2` → Improvements
**Branch:** `main`  
**Release Date:** 26/12/2026 – 6:00 PM

- Updated Sales Performance Dashboard to display the Top 5 highest-ranked items.
- Configured Cross-Origin Resource Sharing (CORS).

--- 

## 🧪 API Testing

The following screenshots demonstrate API testing using **Postman**.

### 1. Register

![Register API](documents/images/register.png)

### 2. Authentication

![Authentication API](documents/images/authen.png)

### 3. Refresh Token

![Refresh Token API](documents/images/refreshtoken.png)

### 4. Sample API Call
**Business Question : What are the top 10 best-selling products by number of orders?**
![Top 10 Best Selling Products](documents/images/Top10BestSellingProducts.png)

**Business Question : Which cities or states have the highest number of customers?**
![HighestRankingCustomerCity.png](documents/images/HighestRankingCustomerCity.png)

### 5. Error Handling

- **Account Already Exists**

  ![Account Already Exists](documents/images/register_exist_account.png)
  </br>
  </br>
- **Unauthorized**

  ![Unauthorized](documents/images/auhten_wrong_pass_user.png)
  </br>
  </br>
- **Logout or Calling API Without Authentication**

  ![Logout](documents/images/logout.png)
  </br>
  </br>
  ![Calling API Without Authentication](documents/images/logout_nerver_authen.png)

### 6. Demo

👉 **Now available on Render** <a href="https://olist-service.onrender.com" target="_blank">
    ***Check it out !..***
  </a>

  ![Lender](documents/images/deploy-render-postman.png)
  </br>
  </br>
  ![Lender](documents/images/deploy-render.png)
 
---  
 
### 🚀 Deployment & DevOps

**Authen-Service** <a href="https://springboot-authenjwtswithmongodb.onrender.com" target="_blank">
For Backend API Health Check
</a>

![Deployment&DevOps_Render_Authen.png](documents/images/Deployment%26DevOps_Render_Authen.png)


**Olist-Service**

[//]: # (**Deployment Branch:** [`DEV-AWS-DEPLOY`]&#40;https://github.com/Thiraporn/olist-service/tree/DEV-AWS-DEPLOY&#41;)

> **Demo:** The [`DEV-AWS-DEPLOY`](https://github.com/Thiraporn/olist-service/tree/DEV-AWS-DEPLOY) branch is used to demonstrate the AWS deployment process.
>
> This is for training purposes. I stopped the AWS services after completing this project.
>
> Please check the [Olist-Service on Render](https://olist-service.onrender.com) for the current health check instead.

**Hello from the browser**

![Deployment&DevOps_AWS_HelloPage.png](documents/images/Deployment%26DevOps_AWS_HelloPage.png)

**Hello from Postman**

![Deployment&DevOps_AWS_HealthCheck.png](documents/images/Deployment%26DevOps_AWS_HealthCheck.png)

**Health Check from Postman**

![Deployment&DevOps_AWS_HealthCheck_Postman.png](documents/images/Deployment%26DevOps_AWS_HealthCheck_Postman.png)


**Sample API Calls**

**Business Question: Which sellers generate the highest total revenue?**

![Deployment&DevOps_AWS_sellers_revenue.png](documents/images/Deployment%26DevOps_AWS_sellers_revenue.png)

**Business Question: Which product categories generate the highest revenue?**

![Deployment&DevOps_AWS_highest-revenue-category.png](documents/images/Deployment%26DevOps_AWS_highest-revenue-category.png)

---

[//]: # (<a href="https://github.com/Thiraporn/Development-Documents/tree/main/documents" target="_blank">)

[//]: # (  Development Documentation)

[//]: # (</a>)


### 🚀 Jenkins Pipeline & Deploy Logs
 
> **Deploy Configurations:** The [Development Documentation](https://github.com/Thiraporn/Development-Documents/tree/main/documents/Deploy_Configurations) demonstrates the AWS deployment process in the section below.

![Deploy_Configurations.png](documents/images/Deploy_Configurations.png)

Here is an example of the Jenkins Pipeline:

![Deployment&DevOps_AWS_Jenkins.png](documents/images/Deployment%26DevOps_AWS_Jenkins.png)

![Deployment&DevOps_AWS_Pipeline.png](documents/images/Deployment%26DevOps_AWS_Pipeline.png)

 
Here is an example of the logs when the Jenkins Pipeline completes successfully:

![Deployment&DevOps_AWS_DeployLogs1.png](documents/images/Deployment%26DevOps_AWS_DeployLogs1.png)

![Deployment&DevOps_AWS_DeployLogs2.png](documents/images/Deployment%26DevOps_AWS_DeployLogs2.png)

---
 


## 🌐 Related Projects,

- Integrated and migrated authentication system to Spring Boot Security with JWT:   
  <img src="https://img.shields.io/badge/Current-Now Focus-success?style=flat-square"/>
  <img src="https://skillicons.dev/icons?i=java,spring,mongodb,postman" height="20"/>  
  <p><a href="https://github.com/Thiraporn/SpringBoot_AuthenWithJWTs" target="_blank">
  Authentication Repository
  </a>|<a href="https://springboot-authenjwtswithmongodb.onrender.com" target="_blank">
  API Health Check
  </a> </p>
 
  <br/>  
  <br/> 
- Data Analysis:  
  <img src="https://img.shields.io/badge/Current-Now Focus-success?style=flat-square"/>
  <img src="https://skillicons.dev/icons?i=python,mysql" height="20"/>  
  <p><a href="https://github.com/Thiraporn/olist_e_commerce" target="_blank">
  E-commerce Sales Analysis Repository 
  </a></p>
  <br/>  
  <br/> 

---