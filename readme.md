# 🚢 Rastro

> Multi-courier shipment tracking application for Argentina

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter)](https://flutter.dev)
[![Supabase](https://img.shields.io/badge/Supabase-Backend-3ECF8E?logo=supabase)](https://supabase.com)
[![BLoC](https://img.shields.io/badge/State-BLoC-blueviolet)](https://bloclibrary.dev)
[![License](https://img.shields.io/badge/License-Proprietary-red.svg)](LICENSE)

Cross-platform mobile application that aggregates tracking information from 
multiple Argentine courier services (Correo Argentino, Andreani, OCA) into 
a unified, user-friendly interface.

> This is a showcase repository demonstrating architecture and 
> technical implementation. Source code is proprietary and available upon 
> request for verified opportunities.

---

## 📱 Screenshots

<p align="center">
  <img src="screenshots/01-login.jpg" width="250" alt="Login Screen"/>
  <img src="screenshots/03-home-with-shipments.jpg" width="250" alt="Home Screen"/>
  <img src="screenshots/04-add-shipment.jpg" width="250" alt="Add Shipment"/>
</p>

<p align="center">
  <img src="screenshots/05-search-filter.jpg" width="250" alt="Search & Filter"/>
  <img src="screenshots/06-profile.jpg" width="250" alt="Profile"/>
</p>

---

## 🎯 Project Status

**Current Phase:** Production-ready MVP  
**Completion:** Authentication & CRUD complete (80%)  
**In Development:** Real-time courier API integration (20%)

### ✅ Completed Features
- [x] Multi-provider authentication (Email OTP + Google OAuth)
- [x] Complete CRUD operations for shipments
- [x] Real-time search and filtering
- [x] Material Design 3 UI with custom theming
- [x] Profile management
- [x] Offline-ready architecture

### 🚧 In Progress
- [ ] Real-time courier API integration
- [ ] Push notifications
- [ ] Delivery time predictions

---

## ✨ Key Features

### 🔐 Advanced Authentication System

**Custom Email OTP Implementation**
- Built from scratch using **Resend API**
- Personal DNS configuration for email delivery
- 8-digit OTP with expiration handling
- Rate limiting and security measures

**Multi-Provider Support**
- Email OTP (custom implementation)
- Google OAuth via Supabase
- **Conflict Detection:** Custom Supabase RPC function prevents duplicate 
  accounts across providers

**Security Features**
- Row-Level Security (RLS) policies
- JWT-based authentication
- Secure session management
- Protected routes with AuthGuard

### 📦 Shipment Management

**Full CRUD Operations**
- Create shipments with courier selection
- Update tracking information
- Delete with confirmation dialogs
- Context menus for quick actions

**Smart Search & Filtering**
- Real-time search by product name or tracking number
- Filter by status (Pending, In Transit, Delivered)
- Filter by courier (Correo Argentino, Andreani, OCA)
- Sort by date (newest/oldest first)

**User Experience**
- Empty state with call-to-action
- Loading states with skeleton screens
- Error handling with retry mechanisms
- Toast notifications for feedback

### 👤 Profile Management

- User avatar display
- Email change with OTP verification
- Secure logout with confirmation
- Account settings

### 🎨 UI/UX Design

**Material Design 3**
- Custom copper/tan color palette
- Smooth animations and transitions
- Bottom sheets for forms
- Backdrop blur effects for dialogs
- Floating action button with menu

**Responsive Design**
- Optimized for all screen sizes
- Tablet support
- Landscape orientation handling

---

## 🛠 Technical Stack

### Frontend
```yaml
Framework: Flutter 3.x
Language: Dart
State Management: BLoC Pattern (flutter_bloc)
UI: Material Design 3
```

### Backend
```yaml
Backend-as-a-Service: Supabase
Database: PostgreSQL
Authentication: Supabase Auth
Real-time: Supabase Realtime
```

### Architecture & Patterns
```yaml
Architecture: Clean Architecture
State Management: BLoC Pattern
Dependency Injection: GetIt (Service Locator)
Routing: auto_route with AuthGuard
Serialization: json_serializable + json_annotation
```

### APIs & Services
```yaml
Email Service: Resend API
Authentication: Supabase Auth + Google OAuth
DNS: Custom configuration for email delivery
```

### Development Tools
```yaml
Version Control: Git + GitHub
Environment: flutter_dotenv
Code Generation: build_runner
```

---

## 📐 Architecture

### High-Level Architecture
```
┌─────────────────────────────────────────┐
│            Presentation Layer            │
│  (Screens, Widgets, BLoC Consumers)     │
└─────────────┬───────────────────────────┘
              │
┌─────────────▼───────────────────────────┐
│          Business Logic Layer            │
│        (BLoCs, Events, States)          │
└─────────────┬───────────────────────────┘
              │
┌─────────────▼───────────────────────────┐
│            Data Layer                    │
│  (Services, Repositories, Models)       │
└─────────────┬───────────────────────────┘
              │
┌─────────────▼───────────────────────────┐
│         External Services                │
│     (Supabase, Resend API)              │
└─────────────────────────────────────────┘
```

### Project Structure
```
lib/
├── blocs/                  # State Management
│   └── shipping_bloc/
│       ├── shipping_bloc.dart
│       ├── shipping_event.dart
│       └── shipping_state.dart
│
├── models/                 # Data Models
│   ├── shipping.dart
│   ├── shipping.g.dart     (generated)
│   └── shipping_filter.dart
│
├── services/               # Business Logic
│   ├── auth_service.dart
│   └── courier_image_service.dart
│
├── views/                  # UI Layer
│   ├── screens/
│   │   ├── auth/
│   │   ├── home/
│   │   ├── profile/
│   │   └── settings/
│   └── widgets/
│
├── routes/                 # Navigation
│   ├── app_router.dart
│   └── app_router.gr.dart  (generated)
│
├── helpers/                # Utilities
│   └── courier_assets.dart
│
├── utils/                  # Constants & Enums
│   ├── enums.dart
│   ├── color_palette.dart
│   └── text_styles.dart
│
├── data/                   # Mock Data
│   └── mock_shipments.dart
│
└── main.dart               # Entry Point
```

## 📈 Future Enhancements

### Phase 2 (In Development)
- [ ] Real-time courier API integration
- [ ] Automatic tracking updates
- [ ] Push notifications

### Phase 3 (Planned)
- [ ] ML-based delivery predictions
- [ ] Multi-user family accounts
- [ ] Export to PDF/Excel
- [ ] Dark mode
- [ ] Biometric authentication

### Phase 4 (Vision)
- [ ] Web dashboard
- [ ] Analytics for delivery patterns
- [ ] Integration with more couriers
- [ ] Barcode scanning for tracking numbers

---



---

## 📧 Contact & Source Code

**For source code access or technical discussions:**

- **Email:** andyarguiwork@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/andr%C3%A9s-arguindegui-8561aa346/
- **Upwork:** https://www.upwork.com/freelancers/~01c0ef30518da1142b

Source code is available under NDA for:
- ✅ Verified job opportunities
- ✅ Technical interviews
- ✅ Contract negotiations
- ✅ Collaborative projects

---

## 📄 License

**Proprietary - Showcase Repository**

This repository is for demonstration purposes only. All rights reserved.

The code, design, and documentation are the intellectual property of 
Andrés Arguindegui and may not be reproduced, distributed, or used 
without explicit written permission.

For licensing inquiries, contact: andyarguiwork@gmail.com

---

## 🙏 Acknowledgments

Built with:
- [Flutter](https://flutter.dev) - UI framework
- [Supabase](https://supabase.com) - Backend infrastructure
- [BLoC](https://bloclibrary.dev) - State management
- [Resend](https://resend.com) - Email delivery
- [Material Design 3](https://m3.material.io) - Design system

---

<p align="center">
  <strong>Built with Flutter 💙</strong>
</p>

<p align="center">
  <sub>© 2025 Andrés Arguindegui. All rights reserved.</sub>
</p>