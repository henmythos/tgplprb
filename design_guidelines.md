# Design Guidelines: TSLPRB Free Mock Test Platform

## Design Approach

**Selected Approach:** Design System - Material Design 3
**Justification:** This is a utility-focused educational tool where clarity, efficiency, and cognitive ease are paramount. Students need to focus on test content without visual distractions. Material Design 3 provides excellent readability, established patterns for quiz interfaces, and strong accessibility foundations.

**Key Design Principles:**
- **Clarity First:** Every element serves comprehension and decision-making
- **Cognitive Ease:** Reduce mental load during high-stress testing situations  
- **Trust & Reliability:** Professional appearance builds confidence in test quality
- **Mobile-Primary:** Most students will access via smartphones

---

## Color Palette

### Light Mode (Primary)
- **Primary:** 210 100% 45% (Deep Blue - trust, focus, education)
- **Primary Container:** 210 100% 95% (Very light blue backgrounds)
- **Secondary:** 200 15% 35% (Muted slate for supporting elements)
- **Surface:** 0 0% 100% (Pure white)
- **Surface Variant:** 210 20% 97% (Subtle gray-blue for cards)
- **Success:** 142 76% 36% (Correct answers)
- **Error:** 0 72% 51% (Wrong answers)
- **On-Surface:** 220 15% 15% (Primary text - dark gray)
- **On-Surface Variant:** 220 10% 45% (Secondary text)

### Dark Mode
- **Primary:** 210 100% 65% (Lighter blue for contrast)
- **Primary Container:** 210 50% 20% (Dark blue backgrounds)
- **Secondary:** 200 15% 65% (Lighter slate)
- **Surface:** 220 15% 12% (Deep charcoal)
- **Surface Variant:** 220 12% 18% (Elevated surfaces)
- **Success:** 142 60% 50% (Adjusted green)
- **Error:** 0 65% 60% (Adjusted red)
- **On-Surface:** 210 20% 95% (Light text)
- **On-Surface Variant:** 210 15% 70% (Muted text)

---

## Typography

**Font Family:** 
- Primary: 'Inter' via Google Fonts (exceptional readability for questions/options)
- Fallback: -apple-system, BlinkMacSystemFont, 'Segoe UI', system-ui

**Type Scale:**
- **Headline (Test Title):** 28px/32px, font-weight 700
- **Question Text:** 20px/30px, font-weight 600  
- **Option Text:** 16px/24px, font-weight 400
- **Body (Instructions):** 16px/24px, font-weight 400
- **Caption (Timer/Progress):** 14px/20px, font-weight 500
- **Result Score:** 36px/42px, font-weight 700

**Letter Spacing:** -0.01em for headlines, 0 for body text

---

## Layout System

**Tailwind Spacing Primitives:** 2, 4, 6, 8, 12, 16
- Tight spacing: p-2, gap-2 (option radio buttons)
- Standard: p-4, gap-4 (card padding, between options)
- Generous: p-6, p-8 (section padding)
- Large: p-12, p-16 (top-level containers on desktop)

**Container Constraints:**
- Max-width: 640px (optimal for question reading)
- Mobile padding: px-4
- Desktop padding: px-6
- Center-aligned for focused attention

**Grid System:**
- Single column for questions (no distractions)
- 2-column for result statistics on desktop
- Always stack to single column on mobile

---

## Component Library

### Start Screen
- **Container:** Centered card, max-w-lg, rounded-2xl shadow-lg
- **Icon:** Large checkmark or clipboard icon (96px) in primary color
- **Heading:** Headline typography with brand name
- **Description:** Body text with test benefits, line-height generous
- **CTA Button:** Full-width on mobile, auto-width centered on desktop, py-4 px-8, rounded-xl

### Question Card
- **Container:** Surface variant background, rounded-2xl, p-6, shadow-md
- **Question Number:** Small badge (e.g., "Question 3 of 10") top-left, caption typography
- **Question Text:** Question typography, mb-6, adequate line-height
- **Options Container:** Vertical stack, gap-3
- **Each Option:** Surface background, border-2 (transparent default, primary when selected), rounded-xl, p-4, hover:bg-surface-variant transition, cursor-pointer
- **Option Layout:** Radio indicator + text in flex layout, gap-3
- **Navigation:** "Next" button bottom-right, "Previous" subtle text button bottom-left (if needed)

### Progress Indicator
- **Position:** Fixed top or below header
- **Style:** Linear progress bar, h-1.5, rounded-full, primary color fill
- **Text:** "3/10 Questions" centered below bar, caption typography

### Results Screen
- **Container:** Centered card like start screen
- **Score Display:** Large result typography, primary color for pass, error color for needs improvement
- **Breakdown:** 2-column grid on desktop: Correct (success color) | Incorrect (error color)
- **Stats Cards:** Individual stat cards with icon, number, label - gap-4
- **Action Buttons:** "Retake Test" (primary), "View Answers" (outline), gap-3, full-width mobile

### Navigation (Optional Header)
- **Container:** bg-surface, border-b, sticky top-0, z-10
- **Logo/Title:** Left-aligned, headline-small typography
- **Dark Mode Toggle:** Right-aligned icon button

### Answer Review (If Implemented)
- **Question Card:** Shows question with all options
- **Correct Answer:** Success background-light, border-2 success
- **User's Wrong Answer:** Error background-light, border-2 error
- **Explanation (If Available):** Body text, surface-variant background, p-4, rounded-lg, mt-2

---

## Animations

**Minimal & Purposeful Only:**
- **Page Transitions:** Simple fade (150ms) between start/quiz/results
- **Option Selection:** Scale(0.98) + background color transition (200ms)
- **Progress Bar:** Smooth width transition (300ms ease-out)
- **Button Interactions:** Built-in browser focus states only
- **NO:** Confetti, slide-ins, complex reveals, or anything distracting during test

---

## Images

**No hero images required** - this is a focused utility tool. Any imagery should be:
- **Icons Only:** Use Heroicons (outline style) for UI elements - clipboard, check-circle, x-circle, arrow-right
- **Illustration (Optional):** Small encouraging illustration on results screen (celebration for good score, "keep trying" for lower scores) - max 200px width
- **Background Patterns:** Very subtle dot or grid pattern on start/results screens only (10% opacity max)

**Icon Placement:**
- Start screen: Large icon above title
- Options: Radio button icons (circle/check-circle)
- Results: Trophy/star icon above score
- Navigation: Menu, dark-mode toggle icons