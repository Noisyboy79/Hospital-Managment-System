# Hospital Management System (Java & MySQL)

## Overview
The Hospital Management System is a simple command-line application developed using Java and MySQL. It is designed to manage patients, doctors, and appointments efficiently. This project demonstrates basic CRUD operations, JDBC database connectivity, and interaction between Java and MySQL. It is intended as a learning project for understanding backend development concepts.

## Features
- **Add Patients:** Allows adding patient details such as name, age, and gender to the database.
- **View Patients:** Displays a list of all patients stored in the database.
- **View Doctors:** Displays a list of all doctors along with their specialties.
- **Book Appointments:** Enables booking an appointment between a patient and a doctor while ensuring doctor availability on the selected date.
- **Exit:** Safely closes the application and the database connection.

## Technologies Used
- Programming Language: Java  
- Database: MySQL  
- IDE: Visual Studio Code (VS Code)  
- Database Connectivity: JDBC  
- JDBC Driver: MySQL Connector/J  

## Prerequisites
- Java Development Kit (JDK) installed and configured  
- MySQL Server installed and running  
- MySQL Connector/J (.jar file)  
- Basic knowledge of Java and SQL  

## Database Setup

### 1. Create Database
```sql
CREATE DATABASE hospital;
```
### 2. Use Database
```sql
USE hospital;
```
### 3. Create Tables
#### Patients Table
```sql
CREATE TABLE patients (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    age INT NOT NULL,
    gender VARCHAR(10) NOT NULL
);
```
#### Doctors Table
```sql
CREATE TABLE doctors (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    specialty VARCHAR(100) NOT NULL
);
```
#### Appointments Table
```sql
CREATE TABLE appointments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    patient_id INT NOT NULL,
    doctor_id INT NOT NULL,
    appointment_date DATE NOT NULL,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (doctor_id) REFERENCES doctors(id)
);
```
### How to Run
- 1.Download the project.

- 2.Add the MySQL Connector/J .jar file to a lib folder.

- 3.Update database credentials in the HospitalManagement class:
