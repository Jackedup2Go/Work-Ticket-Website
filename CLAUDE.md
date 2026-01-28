# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file, self-contained web application for Ledcor work ticket creation. No build system, no external dependencies, no backend — open `ledcor-work-ticket.html` directly in a browser to run.

## Architecture

Everything lives in **ledcor-work-ticket.html**:
- **CSS** (lines ~7-420): Custom properties for theming, flexbox layout, responsive breakpoint at 768px
- **HTML** (lines ~423-802): 10-step form wizard with progressive disclosure
- **JavaScript** (lines ~805-1369): Vanilla JS with global state, Canvas API for signatures

### Form Steps
1. Form filler selection (subcontractor/client) with email verification
2. Subcontractor information
3. Job & work details (auto-generates ticket number OL-XXXXXX)
4. Equipment details (dynamic table rows)
5. Material details (dynamic table rows)
6. Labor details (dynamic table rows)
7. Meals & hotels
8. Review summary
9. Client approval & signature (canvas draw or typed)
10. Confirmation with recipient list

### Key Global State
- `currentStep` / `currentLanguage` ('en'/'fr') / `ticketNumber` / `signaturePad` / `signatureMode`

### Bilingual Support
All UI text is driven by a `translations` object with 'en' and 'fr' keys. `updateLanguage()` swaps all text dynamically. Any new visible text must be added to both language entries.

## Design Tokens (CSS Custom Properties)
- `--ledcor-blue: #003C71` (primary)
- `--accent-orange: #FF6B35`
- `--success-green: #28A745`
- `--error-red: #DC3545`

## Current Limitations
- Form submission is simulated (no backend)
- Email verification is mocked (auto-populates code)
- IP address on confirmation is randomly generated
- No persistent storage (data lost on page reload)
