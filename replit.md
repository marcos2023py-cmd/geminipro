# Overview

This is a premium accounts sales website built as a single-page application for selling ChatGPT Plus and Gemini Pro accounts. It features a modern, animated UI with a checkout flow that collects customer information and sends order notifications directly via Telegram bot integration from the browser.

# User Preferences

- Preferred communication style: Simple, everyday language
- Explicitly requested: All files in one folder, token exposed in code, no backend API, only HTML/CSS/JavaScript
- Payment flow: Show loading for 5 seconds, then always display error message (intentional design)

# System Architecture

## Frontend Architecture

**Technology Stack:** Pure vanilla HTML, CSS, and JavaScript (no frameworks or build tools)

**Design Pattern:** Single-page application (SPA) with manual DOM manipulation

- Simple page-switching between homepage and checkout views
- State management via global JavaScript variables
- Rich CSS animations: star field backgrounds, glow effects, floating elements, gradients
- Responsive design with mobile support

**Rationale:** Maximum simplicity with no dependencies. All code is directly readable and modifiable.

## Server Architecture

**Technology Stack:** Python SimpleHTTPServer

**Server Purpose:** Only serves static HTML/CSS/JavaScript files - no API endpoints

- Runs on port 5000
- Sets no-cache headers to prevent browser caching issues
- No processing of data or business logic

**Rationale:** Minimal server footprint. The Python server is only for serving files; all functionality is client-side.

## Data Flow

**Client-Side Only:**
- Product selection and form data handled entirely in browser
- Telegram bot token and chat ID are hardcoded in script.js (per user request)
- Orders sent directly from browser to Telegram Bot API via CORS proxy
- No server-side processing or database

**Telegram Integration:**
- Uses corsproxy.io to bypass CORS restrictions
- Browser sends POST request to Telegram Bot API through proxy
- Message formatted with Markdown for order details
- After submission: 5-second loading animation, then error modal (intentional)

**Rationale:** User explicitly requested all logic visible in client-side code without backend protection.

## External Dependencies

**CORS Proxy (corsproxy.io):**
- Required because browsers block direct Telegram API calls (CORS policy)
- Public third-party service that forwards requests to Telegram
- **Security Note:** All data passes through this external proxy

**Telegram Bot API:**
- Direct integration from browser JavaScript
- Token and Chat ID exposed in source code (per user request)
- Message format: Markdown with emojis for visual appeal
- Receives: product name, price, customer name, email, address, timestamp

**No Build Tools:** No npm, webpack, vite, or any bundlers. Pure static files.

**No Database:** Orders only stored in Telegram messages.