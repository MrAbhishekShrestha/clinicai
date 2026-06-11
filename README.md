# ClinicAI - Clinical Management System with Voice Recognition

ClinicAI is a comprehensive clinic management system designed to streamline patient care, appointment management, and clinical documentation. The system enables seamless collaboration between patients, doctors, and administrative staff with an intuitive interface and powerful backend infrastructure.

## 🌟 Key Features

- **User Management**: Role-based access for patients, doctors, and administrators
- **Appointment Management**: Patients can book appointments with calendar view; doctors and admins can view, edit, accept, or reject appointment requests
- **Voice Recognition**: Integrated voice-to-text transcription during patient registration and clinical encounters using Mozilla DeepSpeech
- **Clinical Encounter Documentation**: Automated note-taking through voice recognition during doctor-patient interactions
- **Cross-Platform Access**: Web and mobile applications with seamless synchronization
- **Secure Authentication**: Bearer token-based authentication for API security
- **RESTful API**: Comprehensive API with full documentation

## 📋 Project Overview

```
┌───────────────────────────────────────────────────────────┐
│            ClinicAI - Clinical Management System          │
├────────────────────────────┬──────────────────────────────┤
│      Frontend (Angular)    │    Backend (Django/DRF)      │
│  - Web (Ionic + Capacitor) |  - REST API                  │
│  - Mobile (Android)        │  - Voice Recognition Module  │
│  - Hosted on Netlify       │  - Hosted on AWS             │
└────────────────────────────┴──────────────────────────────┘
```

## 🏗️ System Architecture

<img src="assets/clinicai-system-arc.png" width="650" alt="ClinicAI System Architecture Diagram">

## 🎤 Voice Recognition Architecture

The voice recognition module enables real-time transcription during clinical encounters:

<img src="assets/clinicai-voice.png" width="650" alt="ClinicAI Voice Recognition Module Design">

## 📊 Database Schema

<img src="assets/clinicai-erd.png" width="650" alt="ClinicAI Entity Relationship Diagram">

## 📸 User Interface

Landing Page:
<img src="assets/clinicai-ui-landing.png" width="650" alt="Landing Page">

Dashboard:
<img src="assets/clinicai-ui-dashboard.png" width="650" alt="Dashboard">

Appointment:
<img src="assets/clinicai-ui-appointment.png" width="650" alt="Appointment Page">

Diagnosis:
<img src="assets/clinicai-ui-diagnosis.png" width="650" alt="Diagnosis">

## 🛠️ Technology Stack

### Frontend

- **Framework**: Angular
- **Platform**: Ionic (Cross-platform - Web & Mobile)
- **Hosting**: Netlify
- **Mobile Build**: Capacitor for Android
- **Language**: TypeScript

### Backend

- **Framework**: Django (Python 3.8+)
- **API**: Django REST Framework (DRF)
- **Voice Recognition**: Mozilla DeepSpeech
- **Database**: PostgreSQL
- **Hosting**: AWS Elastic Beanstalk
- **Language**: Python 3.8+

### Key Dependencies

- Django >= 3.2.4
- Django Rest Framework >= 3.12.4
- Django Environ >= 0.9.0
- Psycopg2 >= 2.8.6

## 🌐 Live Deployment

- **Frontend (Web & Mobile)**: https://bejewelled-marshmallow-b949b6.netlify.app/
- **Backend API Documentation**: http://backend-cms3.eba-fdjnmcbd.ap-southeast-1.elasticbeanstalk.com/api/docs/

## 🚀 Getting Started

### Frontend Setup

For detailed setup instructions for the web and mobile applications, see:

- [Frontend README](frontend-cms/README.md)

### Backend Setup

For detailed setup instructions for the Django backend, API usage, and voice recognition engine setup, see:

- [Backend README](backend-cms/README.md)

## 📁 Project Structure

```
fyp/
├── README.md                  # This file
├── frontend-cms/              # Angular/Ionic frontend application
│   └── ClinicAI/             # Main frontend project
├── backend-cms/               # Django backend application
│   ├── appointment/           # Appointment management module
│   ├── clinic/               # Clinic information module
│   ├── diagnosis/            # Diagnosis documentation module
│   ├── encounter/            # Patient encounter module
│   ├── users/                # User management module
│   ├── voice_recognition/    # Voice-to-text recognition module
│   └── backend_cms/          # Django project settings
└── db.sqlite3                # Development database
```

## 📚 Core Modules

### Backend Modules

**Appointment Module** (`backend-cms/appointment/`)

- Manage appointment bookings, status tracking, and calendar synchronization
- Query parameters: `status=unattended`, `status=attended`, or all appointments

**User Module** (`backend-cms/users/`)

- User registration, authentication, and role management
- Support for patient, doctor, and admin roles

**Clinic Module** (`backend-cms/clinic/`)

- Clinic information and management
- Multi-clinic support

**Diagnosis Module** (`backend-cms/diagnosis/`)

- Clinical diagnosis documentation and ICD coding
- Diagnosis notes and medical records

**Encounter Module** (`backend-cms/encounter/`)

- Patient-doctor encounter tracking
- Clinical session documentation
- Appointment linkage

**Voice Recognition Module** (`backend-cms/voice_recognition/`)

- Speech-to-text transcription using Mozilla DeepSpeech
- Real-time voice packet processing
- Medical terminology support

## 🔐 Authentication

The system uses **Bearer Token Authentication** for all API requests. Include the authentication token in the request header:

```
Authorization: Bearer <your_token_here>
```

## 🎙️ Voice Recognition API

**Endpoint**: `POST /api/stt`

**Required Header**:

```
Content-Disposition: attachment; filename="speech.wav"
```

Voice packets are sent from the client, processed on the server using Mozilla DeepSpeech, and returned as transcribed text.

## 🧪 Quality Assurance

The project follows **Test-Driven Development (TDD)** principles strictly for backend API development. All backend modules include comprehensive test suites covering:

- Model tests
- API endpoint tests
- Integration tests

## 📝 API Documentation

Complete API documentation is available at:

- **Local**: http://127.0.0.1:8000/api/docs (when running locally)
- **Live**: http://backend-cms3.eba-fdjnmcbd.ap-southeast-1.elasticbeanstalk.com/api/docs/

## 🌍 Network Setup for Development

When debugging the frontend mobile application locally, allow communication between the Django server and devices on the same network:

```bash
python manage.py runserver 0.0.0.0:8000
```

## 👥 Authors and Acknowledgment

- Abhishek Shrestha
- Isaac Lee Kian Min
- Lee Zi Yan

## 📖 Additional Resources

- [Frontend README](frontend-cms/README.md) - Web and mobile application setup and usage
- [Backend README](backend-cms/README.md) - Backend server setup, installation, and API usage
- [Voice Recognition Engine Guide](backend-cms/voice_recognition/engine/engine.md) - DeepSpeech setup and model files
