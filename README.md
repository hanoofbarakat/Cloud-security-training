# Cloud Security Training Simulator

An interactive educational cybersecurity platform designed to simulate cloud security operations and demonstrate practical security concepts through hands-on exercises.

## Overview

The Cloud Security Training Simulator provides a local training environment where users can explore cloud security mechanisms, analyze suspicious activities, manage access permissions, and practice data protection techniques.

The simulator is designed around four main security domains inspired by AWS cloud services.

## Core Modules

### 1. Encryption & Key Management (KMS)
- Simulated encryption key management.
- User-based key access authorization.
- Actual local file encryption using AES-256-GCM.
- File decryption and integrity verification.
- PBKDF2-based key derivation using SHA-256.

### 2. CloudTrail Log Analysis
- Simulated cloud activity logs.
- Event inspection and filtering.
- Suspicious activity identification.
- Analysis of user activity, timestamps, source IPs, and affected resources.

### 3. Identity & Access Management (IAM)
- User creation and role assignment.
- Group-based access management.
- Permission testing.
- Access control simulation.
- Least Privilege principle demonstration.

### 4. Backup & Recovery
- Backup vault configuration simulation.
- Backup plan creation.
- Backup scheduling and retention configuration.
- Simulated resource deletion.
- Backup restoration exercises.

## Technologies

- HTML5
- CSS3
- JavaScript
- Web Crypto API
- AES-256-GCM
- PBKDF2
- SHA-256

## Architecture

The application runs locally in a modern web browser.

No external cloud account or AWS credentials are required.

## Important Security Notes

This project is an educational simulator.

- KMS, IAM, CloudTrail, and AWS Backup functionalities are simulated.
- No actual AWS infrastructure is accessed.
- File encryption and decryption are performed locally using the browser's Web Crypto API.
- Training users, logs, and cloud resources are simulated data.

## Running the Project

1. Download or clone this repository.
2. Open the HTML file through a local development server.
3. Access the application using a modern web browser.

## Project Objective

To provide a practical learning environment for understanding cloud security operations, data encryption, identity and access management, security monitoring, and disaster recovery concepts.

## Author

Hanoof Abdulrahman Barakat

Cybersecurity | Digital Forensics | Incident Response
