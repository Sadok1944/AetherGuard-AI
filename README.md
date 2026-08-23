# AetherGuard AI

**Intelligent Network Threat Detection & Automated Response System for Cloud Environments**

AetherGuard AI is a personal project I built to deepen my skills in Cybersecurity, Network Analysis, Cloud Computing, and Artificial Intelligence.  

The goal is to create an intelligent system capable of detecting network anomalies and advanced threats using Machine Learning, then automatically responding to them in a Cloud environment (AWS).

## Problem

Traditional signature-based Intrusion Detection Systems struggle to detect zero-day attacks and sophisticated threats. Modern Network Detection and Response (NDR) solutions that use AI are powerful but often expensive and complex.  

This project is my attempt to design and implement a practical, end-to-end AI-powered threat detection system.

## Key Features

- Network traffic analysis using Zeek
- Anomaly detection with Machine Learning (Isolation Forest and other models)
- Alerting dashboard
- Automated response on AWS (Security Groups)
- Fully containerized with Docker

## Tech Stack

- **Language:** Python 3.11+
- **Network Analysis:** Zeek
- **Machine Learning:** Scikit-learn
- **Dashboard:** Streamlit
- **Cloud:** Amazon Web Services (EC2, S3, Security Groups)
- **Containerization:** Docker & Docker Compose
- **Version Control:** Git & GitHub

## Project Structure

```bash
AetherGuard-AI/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── src/
│   ├── data/
│   ├── features/
│   ├── models/
│   ├── detection/
│   ├── response/
│   └── dashboard/
├── configs/
├── scripts/
├── docs/
├── docker/
└── tests/
