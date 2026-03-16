# Deployment Approaches

This project demonstrates deployment of the **Express Frontend** and **Flask Backend** using three different approaches on AWS.

---

## 1. Deployment on Single EC2 Instance

In this approach, both the **frontend (Express)** and **backend (Flask)** services were deployed on the same EC2 instance.

### Steps
- Launch an EC2 instance.
- Install required tools: **Node.js, Python, PM2, Docker (optional)**.
- Clone both frontend and backend repositories.
- Install dependencies using:
  - `npm install` for Express
  - `pip install -r requirements.txt` for Flask
- Run both applications using **PM2**.

### Ports Used
- Express Frontend → `3000`
- Flask Backend → `5000`

This approach is simple and useful for **development or small applications**.

---

## 2. Deployment on Two Separate EC2 Instances

In this setup, the services were separated for better scalability.

### Architecture
- **EC2 Instance 1** → Express Frontend
- **EC2 Instance 2** → Flask Backend

### Steps
- Launch two EC2 instances.
- Deploy frontend on one instance and backend on another.
- Install required dependencies on each instance.
- Start services using **PM2**.
- Configure the frontend to communicate with the backend using the backend EC2 **public IP**.

This approach improves **service isolation and scalability**.

---

## 3. Deployment using ECR and ECS

In this deployment method, applications were containerized and deployed using **AWS container services**.

### Steps
1. Create Docker images for:
   - Express Frontend
   - Flask Backend

2. Push images to **Amazon Elastic Container Registry (ECR)**.

3. Create **ECS Task Definitions** for both services.

4. Create **ECS Services** to run the containers.

5. Configure networking and ports to expose the applications.

### Benefits
- Containerized deployment
- Easier scaling
- Managed container orchestration
- Integration with AWS infrastructure

---

## Technologies Used

- Node.js
- Express
- Python
- Flask
- Docker
- AWS EC2
- Amazon ECR
- Amazon ECS
- PM2
