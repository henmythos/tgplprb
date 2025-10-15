# TSLPRB Free Mock Test Platform

## Overview

This is a free mock test platform for the TSLPRB (Telangana State Law and Order Police) exam. The application provides daily practice tests with no login required, featuring a clean, mobile-first interface designed for students preparing for the Telangana Police exam. Questions are fetched from Google Sheets, allowing easy content management without code changes.

## Current Status

✅ **Application is fully functional and tested**
- Beautiful, responsive UI following Material Design 3 principles
- Google Sheets integration with fallback sample questions
- Complete quiz flow: Start → Quiz → Results
- 30-minute timer with auto-submit functionality
- Detailed answer review with explanations
- Mobile-optimized design

## User Preferences

Preferred communication style: Simple, everyday language.

## How to Configure Google Sheets (Optional)

The app currently works with 10 sample questions. To connect your own Google Sheet:

1. **Set the Sheet ID**: Add an environment variable `GOOGLE_SHEET_ID` with your Google Sheet ID
   - Find the ID in your sheet's URL: `https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/edit`

2. **Sheet Structure**: Your Google Sheet should have these columns (Row 1 = Headers, Data starts from Row 2):
   - **Column A**: Question ID (e.g., "1", "2", "3")
   - **Column B**: Question Text
   - **Column C**: Option A
   - **Column D**: Option B
   - **Column E**: Option C
   - **Column F**: Option D
   - **Column G**: Correct Answer (must be "A", "B", "C", or "D")
   - **Column H**: Explanation (optional)

3. The Google Sheets connection is already authorized via Replit Connectors

## System Architecture

### Frontend Architecture

**Technology Stack:**
- **Framework:** React 18 with TypeScript
- **Routing:** Wouter (lightweight client-side routing)
- **State Management:** TanStack Query (React Query) for server state
- **UI Components:** Radix UI primitives with shadcn/ui design system
- **Styling:** Tailwind CSS with custom Material Design 3 inspired theme

**Design System:**
- Based on Material Design 3 principles for clarity and cognitive ease
- Custom color palette with deep blue primary (#0066CC) for trust and focus
- Light mode optimized (dark mode ready)
- Mobile-first responsive design (primary breakpoint at 768px)
- Inter font family for exceptional readability
- Custom CSS variables for theming with HSL color format

**Component Structure:**
- **StartScreen**: Welcome screen with feature highlights and start button
- **QuizScreen**: Main quiz interface with:
  - Progress indicator (Question X of Y)
  - 30-minute countdown timer
  - Question display with 4 options (A, B, C, D)
  - Navigation (Previous/Next/Submit buttons)
  - Answer tracking
- **ResultsScreen**: Results page with:
  - Score display and percentage
  - Correct/Incorrect breakdown
  - Detailed answer review with explanations
  - Try Again and Print buttons

### Backend Architecture

**Technology Stack:**
- **Runtime:** Node.js with Express
- **Language:** TypeScript with ESNext modules
- **Build Tool:** esbuild for production builds
- **Development:** tsx for hot-reload development server

**API Design:**
- RESTful API with single endpoint: `GET /api/questions`
- Questions fetched from Google Sheets via googleapis
- Automatic fallback to sample questions when sheets unavailable
- Express middleware for request logging and error handling

**Server Structure:**
- Vite integration for development with HMR
- Static file serving for production builds
- Custom error handling middleware
- Request/response logging with duration tracking

### Data Storage Solutions

**Question Management:**
- **Primary Source:** Google Sheets integration via googleapis
- **Authentication:** Replit Connectors OAuth system for Google Sheets access
- **Fallback:** 10 in-memory sample questions when sheets unavailable or not configured
- **Schema:** Structured questions with id, question text, 4 options, correct answer, optional explanation

**Session Management:**
- Client-side only (no user authentication required)
- Quiz state managed in React component state
- Results calculated on client-side
- No persistence between sessions (by design for simplicity)

**Data Models:**
```typescript
Question {
  id: string
  question: string
  options: string[4]
  correct: "A" | "B" | "C" | "D"
  explanation?: string
}

QuizResult {
  score: number
  totalQuestions: number
  percentage: number
  answers: UserAnswer[]
  completedAt: string
}
```

### External Dependencies

**Google Sheets Integration:**
- **Library:** googleapis (Google Sheets API v4)
- **Authentication:** OAuth2 via Replit Connectors
- **Connection:** `conn_google-sheet_01K7K4M8A7SBW1H728B1VSG4D2`
- **Environment:** REPLIT_CONNECTORS_HOSTNAME, REPL_IDENTITY for authentication
- **Sheet Structure:** Row 1 headers, data starts row 2, columns: ID, Question, Option A-D, Correct Answer, Explanation (optional)
- **Fallback Behavior:** Automatically uses sample questions if sheet is not configured or errors occur

**UI Component Libraries:**
- **Radix UI:** Headless accessible components (dialogs, progress, badges, etc.)
- **shadcn/ui:** Pre-styled component variants built on Radix
- **Lucide React:** Icon library for UI elements (ClipboardCheck, Clock, Trophy, etc.)

**Development Tools:**
- **Vite:** Frontend build tool and dev server with HMR
- **Replit Plugins:** Runtime error overlay, cartographer, dev banner for Replit environment

**Type Safety:**
- Zod for runtime schema validation
- TypeScript strict mode enabled
- Shared types between client and server via `/shared` directory

**Styling & Utilities:**
- Tailwind CSS with PostCSS for processing
- clsx + tailwind-merge for conditional className handling
- class-variance-authority for component variants
- Custom elevation system (hover-elevate, active-elevate-2) for interactions

## Sample Questions

The app includes 10 sample questions covering:
1. Capital of Telangana (Hyderabad)
2. Fundamental rights in India (Right to Education)
3. IPC full form (Indian Penal Code)
4. Iron Man of India (Sardar Vallabhbhai Patel)
5. Minimum age for police force (18 years)
6. Freedom of speech article (Article 19)
7. Police emergency number (100)
8. IPC sections (Copyright NOT in IPC)
9. Telangana formation year (2014)
10. FIR full form (First Information Report)

## Testing

✅ **End-to-end test completed successfully**
- All 25 test steps passed
- Quiz flow verified from start to results
- Timer, navigation, and answer selection working correctly
- Results screen displaying proper score and review
- Restart functionality confirmed

## Recent Changes (October 15, 2025)

- ✅ Initial application setup with Google Sheets integration
- ✅ Implemented complete quiz flow (Start → Quiz → Results)
- ✅ Added 30-minute timer with auto-submit
- ✅ Created beautiful UI following Material Design 3 guidelines
- ✅ Added detailed answer review with explanations
- ✅ Implemented responsive design optimized for mobile
- ✅ Added loading states and error handling
- ✅ Configured Google Sheets connector authentication
- ✅ Added fallback sample questions for development/testing
- ✅ Comprehensive end-to-end testing completed

## Known Issues & Future Enhancements

**Minor Accessibility:**
- Option buttons could benefit from aria-pressed attribute for better screen reader support

**Planned Features:**
- Question categories and subject-wise filtering
- Analytics dashboard to track test performance over time
- Bookmark/flag feature for reviewing specific questions
- Previous test history with date-wise performance tracking
- PDF export for detailed score reports with answer key
