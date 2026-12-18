# Trinetra – AI-Based Road Damage Detection and Reporting System

## 1. Project Overview
Trinetra is an AI-based road damage detection and reporting system designed to identify road damages such as potholes and cracks using Artificial Intelligence and Deep Learning.
The project combines AI-based image analysis with a web-based reporting platform. The MERN stack is used to develop the web application, while a YOLOv8-based model supports road damage detection.
The main objective is to help identify road damage efficiently and support better road maintenance and public safety.

## 2. Technologies Used
**Frontend:**
- React.js
- HTML
- CSS
- JavaScript
  
**Backend:**
- Node.js
- Express.js
  
**Database:**
- MongoDB
  
**AI and Deep Learning:**
- Python
- YOLOv8
- ONNX Runtime

## 3. Key Features
- AI-based road damage detection.
- Pothole and crack identification.
- Web-based road damage reporting system.
- User-friendly interface.
- Integration of AI detection with a web application.

## 4. Project Structure

- `client/` – Frontend application.
- `server/` – Backend application.
- `README.md` – Project documentation.

## 5. Model Setup
Copy your trained model to:
`client/public/model/best.onnx`
The model should be exported with an image size of 416 (`imgsz=416`).

## 6. Server Setup
Open the terminal and execute the following commands:

Step 1: Navigate to the server folder
```bash
cd server
```
Step 2: Install dependencies
```bash
npm install
```
Step 3: Configure environment variables
Copy `.env.example` to `.env` and fill in the following values:
- MONGO_URI
- JWT_SECRET
- Cloudinary keys
- ADMIN_EMAIL
- ADMIN_PASSWORD
  
Step 4: Seed the admin user
```bash
npm run seed
```
This creates the admin user once.

Step 5: Start the server
```bash
npm run dev
```
Server URL:
`http://localhost:5000`

## 7. Client Setup
Open another terminal and execute:

Step 1: Navigate to the client folder
```bash
cd client
```
Step 2: Install dependencies
```bash
npm install
```
Step 3: Start the client
```bash
npm run dev
```
Laptop:
Open `https://localhost:5173`

Phone (same Wi-Fi):
Open the `https://<laptop-ip>:5173` address printed by Vite and accept the certificate warning if prompted.

## 8. Team Details
This project was developed as a collaborative final-year academic project.
Team Members:
1. S. Ramya Gayathri
2. T. Uma Maheshwari
3. S. Jubedha Begum
4. M. Sri Harsha
5. V. Diwakar

## 9. Original Repository
Original GitHub Repository:
https://github.com/Jithu0001/Trinetra
This repository is a fork of the original project. Original project ownership and team contributions are acknowledged.

## 10.My Contribution
- Studied and understood the project architecture and workflow.
- Contributed to project documentation and GitHub repository organization.
- Assisted in testing the web application and verifying its basic functionality.
- Worked on understanding the integration of the MERN stack with the AI-based road damage detection model.
- Participated in project development discussions and improvements.
  
## 11. Project Status
Final-Year Academic Team Project.
