# 🚢 Rastro

> Multi-courier shipment tracking application for Argentina

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter)](https://flutter.dev)
[![Supabase](https://img.shields.io/badge/Supabase-Backend-3ECF8E?logo=supabase)](https://supabase.com)
[![BLoC](https://img.shields.io/badge/State-BLoC-blueviolet)](https://bloclibrary.dev)
[![License](https://img.shields.io/badge/License-Proprietary-red.svg)](LICENSE)

Cross-platform mobile application that aggregates tracking information from 
multiple Argentine courier services (Correo Argentino, Andreani, OCA) into 
a unified, user-friendly interface.

> **📌 Note:** This is a showcase repository demonstrating architecture and 
> technical implementation. Source code is proprietary and available upon 
> request for verified opportunities.

---

## 📱 Screenshots

<p align="center">
  <img src="screenshots/01-login.png" width="250" alt="Login Screen"/>
  <img src="screenshots/03-home-with-shipments.png" width="250" alt="Home Screen"/>
  <img src="screenshots/04-add-shipment.png" width="250" alt="Add Shipment"/>
</p>

<p align="center">
  <img src="screenshots/05-search-filter.png" width="250" alt="Search & Filter"/>
  <img src="screenshots/06-profile.png" width="250" alt="Profile"/>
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

---

## 🔄 State Management Flow

### BLoC Pattern Implementation
```dart
// Example: Adding a shipment

User Action (Add Button)
        ↓
ShippingEvent.addShipment(newShipment)
        ↓
ShippingBloc receives event
        ↓
emit(ShippingLoading())
        ↓
Call ShippingService.addShipment()
        ↓
Supabase INSERT with RLS check
        ↓
Success → emit(ShippingSuccess(updatedList))
Error → emit(ShippingError(message))
        ↓
UI reacts to new state
```

### State Types

- `ShippingInitial`: Initial state
- `ShippingLoading`: Operation in progress
- `ShippingSuccess`: Operation succeeded + data
- `ShippingError`: Operation failed + error message

---

## 🔐 Authentication Flow

### Email OTP Flow
```
1. User enters email
2. Frontend → Resend API (generate + send OTP)
3. User receives email (via custom DNS)
4. User enters 8-digit code
5. Frontend validates OTP
6. If valid → Supabase createUser()
7. JWT token stored → Navigate to Home
```

### Google OAuth Flow
```
1. User clicks "Continue with Google"
2. Supabase OAuth popup
3. Google authentication
4. Check provider conflict (custom RPC)
5. If no conflict → Create/login user
6. JWT token stored → Navigate to Home
```

### Provider Conflict Detection

Custom Supabase RPC function checks:
- Email already exists with different provider?
- Prevent duplicate accounts
- Return clear error message

---

## 🗄 Database Schema

### Tables

**shipments**
```sql
CREATE TABLE shipments (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) NOT NULL,
  tracking_number VARCHAR(100) NOT NULL,
  courier VARCHAR(50) NOT NULL,
  product_name VARCHAR(255) NOT NULL,
  status VARCHAR(50) NOT NULL,
  notes TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Row-Level Security (RLS) Policies**
```sql
-- Users can only see their own shipments
CREATE POLICY "Users can view own shipments" 
  ON shipments FOR SELECT 
  USING (auth.uid() = user_id);

-- Users can only insert their own shipments
CREATE POLICY "Users can insert own shipments" 
  ON shipments FOR INSERT 
  WITH CHECK (auth.uid() = user_id);

-- Users can only update their own shipments
CREATE POLICY "Users can update own shipments" 
  ON shipments FOR UPDATE 
  USING (auth.uid() = user_id);

-- Users can only delete their own shipments
CREATE POLICY "Users can delete own shipments" 
  ON shipments FOR DELETE 
  USING (auth.uid() = user_id);
```

**Indexes**
```sql
CREATE INDEX idx_shipments_user_id ON shipments(user_id);
CREATE INDEX idx_shipments_status ON shipments(status);
CREATE INDEX idx_shipments_courier ON shipments(courier);
```

[Ver documentación completa →](docs/DATABASE_SCHEMA.md)

---

## 🎨 Design System

### Color Palette

**Primary Colors**
- Copper: `#B87333`
- Tan: `#D2B48C`
- Dark Brown: `#8B4513`

**Semantic Colors**
- Success: `#4CAF50`
- Error: `#F44336`
- Warning: `#FF9800`
- Info: `#2196F3`

**Courier-Specific Colors**
- Correo Argentino: Blue
- Andreani: Orange
- OCA: Green

### Typography

- **Headings:** Roboto Bold
- **Body:** Roboto Regular
- **Captions:** Roboto Light

---

## 🧪 Code Quality

### Architecture Principles

✅ **Clean Architecture**
- Clear separation of concerns
- Dependency inversion
- Testable business logic

✅ **BLoC Pattern**
- Unidirectional data flow
- Predictable state management
- Easy to test and debug

✅ **Dependency Injection**
- GetIt service locator
- Loose coupling
- Easy to mock for testing

### Code Standards

- Type-safe models with JSON serialization
- Proper error handling throughout
- Null safety enabled
- Code generation for boilerplate
- Documentation comments
- Consistent naming conventions

---

## 🚀 Technical Highlights

### What I Built

**Authentication System**
- Custom OTP implementation (not a library)
- Resend API integration
- Personal DNS configuration
- Multi-provider conflict detection

**State Management**
- BLoC architecture from scratch
- Complex event/state handling
- Optimistic UI updates
- Error recovery mechanisms

**Backend Integration**
- Supabase setup and configuration
- Custom RLS policies
- Custom RPC functions
- Real-time subscriptions (prepared)

**UI/UX**
- Material Design 3 implementation
- Custom theming system
- Smooth animations
- Responsive layouts

### Challenges Solved

**Provider Conflict Detection**
- Problem: Users could create duplicate accounts via different auth methods
- Solution: Custom Supabase RPC function checking email across providers

**Custom OTP System**
- Problem: Need secure, reliable OTP without third-party auth library
- Solution: Built from scratch with Resend API + custom DNS

**Real-time Search Performance**
- Problem: Lag when filtering large shipment lists
- Solution: Optimized BLoC implementation with debouncing

**Secure Email Delivery**
- Problem: Generic email services flagged as spam
- Solution: Personal DNS configuration with SPF/DKIM records

---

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

## 📚 Documentation

- [Architecture Details](docs/ARCHITECTURE.md)
- [Authentication Flow](docs/AUTH_FLOW.md)
- [Database Schema](docs/DATABASE_SCHEMA.md)

---

## 📧 Contact & Source Code

**For source code access or technical discussions:**

- **Email:** andyargui04@gmail.com
- **LinkedIn:** [Your LinkedIn]
- **Upwork:** [Your Upwork Profile]
- **Portfolio:** [Your Portfolio Site]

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

For licensing inquiries, contact: andyargui04@gmail.com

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