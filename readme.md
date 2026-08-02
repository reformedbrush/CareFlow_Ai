# CareFlow AI

CareFlow AI is an AI-powered documentation and care management platform designed to streamline administrative tasks for disability support workers and aged care professionals.

The platform assists staff in creating professional shift notes, incident reports, medication records, and participant documentation using artificial intelligence, while maintaining secure data management and enterprise-grade security practices.

## Problem

Support workers spend a significant portion of their shift writing repetitive documentation, reducing the time available for participant care. Manual documentation is also prone to inconsistencies, missing information, and formatting issues.

CareFlow AI aims to reduce documentation time while improving the quality, consistency, and accuracy of care records.

## Features

- Secure user authentication and role-based access control
- Participant profile management
- AI-assisted shift note generation
- AI-powered incident report creation
- Voice-to-text documentation
- Medication administration logging
- Behaviour tracking and intervention history
- Dashboard with care analytics
- PDF report generation
- Audit logging for compliance
- Responsive web interface

## Tech Stack

### Frontend

- React
- TypeScript
- Tailwind CSS
- shadcn/ui

### Backend

- FastAPI (Python)

### Database

- PostgreSQL
- SQLAlchemy

### Authentication

- Supabase Authentication

### AI

- OpenAI API

### DevOps

- Docker
- GitHub Actions
- CI/CD

### Cloud

- Microsoft Azure (planned deployment)

## Architecture

React Frontend
↓
FastAPI REST API
↓
PostgreSQL Database
↓
OpenAI API
↓
Supabase Authentication

## Security

The project follows modern secure software development principles including:

- JWT Authentication
- Role-Based Access Control (RBAC)
- Password hashing
- Input validation
- Secure API design
- Audit logging
- HTTPS deployment
- OWASP Top 10 mitigation strategies

## Future Enhancements

- Offline mobile application
- AI risk prediction
- Care trend analytics
- Calendar and scheduling
- NDIS reporting templates
- Multi-organisation support
- Speech-to-text optimisation
- FHIR healthcare interoperability

## Status

🚧 Currently under active development.
