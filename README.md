 
# 🛒 ShopiTry – Full-Stack Microservices E-Commerce Ecosystem

![Node.js](https://img.shields.io/badge/Node.js-20.x-green?logo=node.js)
![React](https://img.shields.io/badge/React-18-blue?logo=react)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green?logo=mongodb)
![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws)
![Microservices](https://img.shields.io/badge/Architecture-Microservices-blueviolet)
![JWT](https://img.shields.io/badge/Auth-JWT-black?logo=jsonwebtokens)

## 📌 Project Overview

**ShopiTry** is a full-stack, microservices-based e-commerce platform built using React, Node.js, Express.js, MongoDB Atlas, and AWS services.

The project demonstrates a modern enterprise-style e-commerce architecture where application functionality is divided into independent microservices.

It consists of two separate React applications:

- **Customer Storefront:** An online shopping interface for browsing products, managing shopping carts, checking out, and tracking orders.
- **Admin Dashboard:** An administrative interface for managing products, processing orders, monitoring revenue, and viewing backend service health.

The backend uses a centralized API Gateway, JWT authentication, Role-Based Access Control (RBAC), and independent service responsibilities.

The deployment architecture uses AWS S3, CloudFront, EC2, and Lambda.

## 🎯 Key Features

### 🛍️ Customer Storefront

- Modern responsive e-commerce interface.
- Product browsing and filtering.
- Product quick-view modal.
- Interactive shopping cart drawer.
- Multi-step checkout process.
- Customer registration and authentication.
- JWT-based session authentication.
- Order history and tracking.
- Backend service health monitoring.

### 🛠️ Admin Dashboard

- Admin authentication and RBAC.
- Revenue and sales analytics.
- Product and SKU management.
- Create, update, and delete products.
- Order management and status updates.
- Backend service monitoring.
- Operational dashboard.

### ⚙️ Backend Microservices

- Centralized API Gateway.
- JWT authentication and authorization.
- Independent Catalog Service.
- Shopping Cart Service.
- Order Processing Service.
- Payment Processing Service.
- Notification Service.
- HTTP/REST-based communication.
- Service-specific database separation.

## 🏗️ System Architecture

![ShopiTry Architecture](images/shopitry-architecture.png)

```text
                    INTERNET USERS
                          |
               +----------+----------+
               |                     |
               v                     v
        CUSTOMER STOREFRONT     ADMIN DASHBOARD
            React SPA              React SPA
               |                     |
               +----------+----------+
                          |
                          v
                  API GATEWAY
                 Node.js / Express
                   Port 5000
                          |
        +-----------------+------------------+
        |                 |                  |
        v                 v                  v
   CATALOG SERVICE   CART SERVICE      ORDER SERVICE
     Port 5001        Port 5002          Port 5003
        |                 |                  |
        +-----------------+------------------+
                          |
                   MongoDB Atlas
              Service-specific databases

        +----------------------+----------------------+
        |                                             |
        v                                             v
  PAYMENT SERVICE                         NOTIFICATION SERVICE
    AWS Lambda                                AWS Lambda
```

### AWS Deployment Architecture

```text
                  AWS CLOUD
                      |
             +--------+--------+
             |                 |
             v                 v
         AWS S3           AWS S3
       Storefront        Admin SPA
             |                 |
             +--------+--------+
                      |
                 CloudFront
                      |
                      v
                API GATEWAY
                  EC2 / VM
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Catalog       Cart       Orders
       Service      Service     Service
          |           |           |
          +-----------+-----------+
                      |
                MongoDB Atlas

             AWS Lambda Functions
                |          |
                v          v
             Payment   Notification
```

## 💻 Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React 18 | Frontend development |
| Vite | Development and build tooling |
| Vanilla CSS | Responsive UI and styling |
| Lucide React | Icons |
| JavaScript | Frontend functionality |

### Backend

| Technology | Purpose |
|---|---|
| Node.js 20 | Backend runtime |
| Express.js | REST API development |
| MongoDB Atlas | Cloud database |
| Mongoose | Database object modeling |
| JWT | Authentication |
| RBAC | Role-based authorization |
| CORS | Cross-origin security |
| Express Rate Limit | API rate limiting |

### AWS & Deployment

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Frontend static hosting |
| CloudFront | Content delivery network |
| Amazon EC2 | Backend microservices hosting |
| AWS Lambda | Serverless functions |
| PM2 | Node.js process management |
| MongoDB Atlas | Managed database hosting |

## 📂 Repository Structure

```text
ShopiTry/
│
├── README.md
├── DEPLOYMENT.md
├── start-all.js
├── cleanup-ports.js
│
├── frontend/
│   │
│   ├── storefront/
│   │   └── Customer React Application
│   │
│   └── admin-dashboard/
│       └── Admin React Application
│
└── backend/
    │
    ├── gateway-service/
    │   └── API Gateway and Authentication
    │
    ├── catalog-service/
    │   └── Product Management
    │
    ├── cart-service/
    │   └── Shopping Cart Management
    │
    ├── order-service/
    │   └── Order Processing
    │
    ├── payment-service/
    │   └── Payment Processing
    │
    └── notification-service/
        └── Order Notifications
```

## 🔌 Microservices and Port Registry

| Service | Port | Responsibility |
|---|---:|---|
| Gateway | 5000 | API routing and authentication |
| Catalog | 5001 | Product management |
| Cart | 5002 | Shopping cart operations |
| Order | 5003 | Order processing |
| Payment | 5004 | Payment processing |
| Notification | 5005 | Customer notifications |

*Ports 5004 and 5005 are local development HTTP wrapper ports. AWS Lambda does not require persistent listening ports when deployed.*

## 🚀 Local Development Setup

### Prerequisites

Install the following:

- Node.js 20.x
- npm
- MongoDB Atlas account
- Git
- AWS CLI (for AWS deployment)

### Step 1: Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/ShopiTry.git

cd ShopiTry
```

### Step 2: Configure Environment Variables

Create the required `.env` files for each backend service.

Example:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
```

Configure separate database connection strings and environment variables for services that require them.

Never commit `.env` files or real credentials.

### Step 3: Install Backend Dependencies

Install dependencies for the root launcher and each microservice according to their respective `package.json` files.

### Step 4: Start Backend Microservices

```bash
node start-all.js
```

This launches the six local microservice processes.

### Step 5: Start Customer Storefront

Open another terminal:

```bash
cd frontend/storefront

npm install

npm run dev
```

Open:

http://localhost:5173

### Step 6: Start Admin Dashboard

Open another terminal:

```bash
cd frontend/admin-dashboard

npm install

npm run dev
```

Open:

http://localhost:5174

## 📦 Order Processing Workflow

ShopiTry demonstrates an order lifecycle:

```text
PENDING
   |
   v
PAID
   |
   v
PROCESSING
   |
   v
SHIPPED
   |
   v
DELIVERED
```

The Admin Dashboard allows authorized administrators to manage order status transitions.

Payment processing should be connected to a real payment provider before handling real customer transactions.

## ☁️ AWS Deployment

The application is designed for deployment using:

1. Build both React applications.
2. Upload the generated frontend assets to separate S3 buckets.
3. Configure CloudFront distributions.
4. Deploy long-running Node.js services to EC2.
5. Use PM2 to manage backend processes.
6. Deploy payment and notification handlers to AWS Lambda.
7. Configure environment variables and MongoDB Atlas connectivity.
8. Configure DNS, HTTPS, IAM, logging, and monitoring.

For detailed deployment instructions, see:

[DEPLOYMENT.md](./DEPLOYMENT.md)

## 🔐 Security Best Practices

- Use JWT authentication and enforce server-side RBAC.
- Store passwords using a secure password hashing algorithm.
- Keep secrets in environment variables or AWS Secrets Manager.
- Never expose MongoDB credentials in frontend code.
- Restrict CORS to approved frontend origins.
- Apply API rate limiting.
- Use HTTPS for all production traffic.
- Apply least-privilege IAM permissions.
- Restrict EC2 security groups to necessary traffic.
- Validate and sanitize incoming API requests.
- Never store payment card details directly in the application.

## 📈 Future Enhancements

- Dockerize all microservices.
- Deploy services using Amazon ECS or EKS.
- Implement CI/CD using GitHub Actions or Jenkins.
- Integrate Redis for caching.
- Introduce asynchronous communication using Amazon SQS or EventBridge.
- Add centralized monitoring using Prometheus and Grafana.
- Integrate AWS CloudWatch logging.
- Implement automated testing and API documentation.
- Add infrastructure provisioning using Terraform.

## 🎓 Learning Outcomes

This project demonstrates practical experience with:

- Full-stack application development.
- Microservices architecture.
- REST API development.
- API Gateway design.
- JWT authentication and RBAC.
- MongoDB database management.
- AWS cloud deployment.
- Serverless application development.
- Frontend hosting with S3 and CloudFront.
- Backend process management with PM2.

## 👨‍💻 Author

**Your Name**

Cloud | DevOps | Full-Stack Development

GitHub: https://github.com/YOUR_USERNAME

---

⭐ If you find this project useful, consider giving the repository a star!

