# SiteLedger

Construction Finance Management App

## Project Structure

```
e:\cc app\
├── mobile/          # React Native + Expo (SDK 54)
└── backend/         # Node.js + Express + MongoDB
```

## Logo Placement

Place your logo files here:

| File | Path |
|------|------|
| **SiteLedger logo** (main) | `mobile/src/assets/logos/siteledger-logo.png` ✅ Already copied |
| **Build Costify logo** | `mobile/src/assets/logos/build-costify-logo.png` |
| **Al-Atash Group logo** | `mobile/src/assets/logos/al-atash-logo.png` |

The SiteLedger transparent logo is already in place. Add the partner logos when you receive them.

## Run Backend

```bash
cd backend
npm install
cp .env.example .env
# Start MongoDB locally, then:
npm run dev
```

API runs at `http://localhost:5000`

## Run Mobile App (Expo Go SDK 54)

```bash
cd mobile
npm install
npx expo start
```

Scan QR code with **Expo Go** app on your phone.

### Important: API URL for Physical Device

Edit `mobile/src/constants/config.ts` and replace `LOCAL_IP` with your computer's local IP address so Expo Go can reach the backend:

```typescript
const LOCAL_IP = '192.168.1.XXX'; // Your PC's IP
```

## What's Completed (Phase 1 + Phase 2 Foundation)

### Mobile
- Full scalable folder structure
- Theme colors and constants
- Navigation (Splash → Onboarding → Auth → Main Tabs)
- Splash screen with SiteLedger branding + partner text
- 3 onboarding slides matching approved UI style
- Login screen (premium dark navy/gold UI + biometric support)
- Signup screen (country/currency auto-select, stable inputs)
- Forgot password screen
- Dashboard with 6 metric cards
- Bottom tab navigation with gold center Add button
- Reusable components (AppButton, AppInput, AppCard, etc.)
- Auth context with SecureStore biometric support
- API client layer ready

### Backend
- Express server with MongoDB/Mongoose
- JWT authentication
- User, Project, ProjectTeamMember, CategoryEntity, Payment, Receipt models
- All REST API routes listed in spec
- Dashboard calculation logic on backend
- Payment status auto-calculation

## Next Steps (Phase 3+)

1. Project list/detail screens (match UI designs)
2. Add Project form
3. Client & outgoing payment flows
4. Contractor/entity management
5. Receipt upload & preview
6. Reports screens
7. Connect dashboard to live API data
