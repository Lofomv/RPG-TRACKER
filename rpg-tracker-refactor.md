# RPG Tracker Full Orchestration Refactor

## Overview
A deep, professional refactoring of the RPG Tracker project. The goal is to correct bugs, improve UI/UX, modularize the codebase, clean dead code, and recreate bad interfaces to provide a premium Dark Fantasy experience for RPG players.

## Project Type
**WEB** (Vanilla JS SPA)

## Success Criteria
- Global state is centralized (no desync between screens).
- UI is entirely responsive, visually cohesive (Premium Dark Fantasy).
- Code is modularized into MVC pattern (Models/State, Controllers/Logic, Views/UI components).
- All buttons and flows (Combat, Profile, Character Creation, Master Panel) are 100% operational.
- Dead code and redundant views removed.

## Tech Stack
- Frontend: HTML5, CSS3 Variables (Design Tokens), Vanilla JavaScript (ES6+ Modules)
- State Management: Vanilla Observer/Pub-Sub Pattern
- Storage: localStorage (with proper serialization/deserialization to preserve state integrity)

## File Structure
- `css/tokens.css` - Design tokens and theme.
- `css/styles.css` - Component scoped styles.
- `js/store/` - Global State Manager (Pub/Sub).
- `js/controllers/` - Game rules, combat logic.
- `js/views/` - UI render functions.
- `js/app.js` - Main App Entry point.

## Task Breakdown

### TASK 01: Centralized State Management (Store Integration)
- **Agent:** `backend-specialist`
- **Skill:** `architecture`
- **Priority:** P0
- **INPUT:** Existing `state.js` and `localStorage` hooks.
- **OUTPUT:** A unified Global Store (Pub/Sub) that handles Players, Bestiary, and Battle.
- **VERIFY:** Console test `Store.dispatch('UPDATE_HP')` correctly triggers subscribed listeners without breaking.

### TASK 02: Design Tokens & Base Theme Setup
- **Agent:** `frontend-specialist`
- **Skill:** `frontend-design`
- **Priority:** P1
- **INPUT:** `css/styles.css` and existing Tailwind.
- **OUTPUT:** `css/tokens.css` with Dark Fantasy color palette, typography and animations.
- **VERIFY:** Visual inspection of `index.html` root looking correct.

### TASK 03: Profile View & Player Interactions Refactor
- **Agent:** `frontend-specialist`
- **Skill:** `clean-code`
- **Priority:** P1
- **INPUT:** `js/profile-view.js` and `js/jogadores-view.js`
- **OUTPUT:** Refactored, bug-free components bound to the new Global Store. Remove redundancy.
- **VERIFY:** Edit player stats updates UI seamlessly.

### TASK 04: Master Panel & Database Views Refactor
- **Agent:** `frontend-specialist`
- **Skill:** `clean-code`
- **Priority:** P1
- **INPUT:** `js/master-view.js` and `js/skills-view.js`
- **OUTPUT:** Clean, easy to use interface for the GM with proper data binding.
- **VERIFY:** Adding/editing a skill/monster shows correct notification.

### TASK 05: Combat System & Battle Grid Refactor
- **Agent:** `game-developer`
- **Skill:** `game-development`
- **Priority:** P1
- **INPUT:** `js/battle-system.js` and `js/battle-view.js`
- **OUTPUT:** Rebuilt combat loops using the Global Store. Fixed broken buttons and logic. Smooth animations.
- **VERIFY:** A full combat turn (Init, Attack, Damage, Next Turn) flows without JS errors.

### TASK 06: App Initialization & Dead Code Cleanup
- **Agent:** `orchestrator`
- **Skill:** `systematic-debugging`
- **Priority:** P2
- **INPUT:** `app.js` and old unused scripts.
- **OUTPUT:** Robust boot sequence. Deletion of unused methods/files.
- **VERIFY:** App boots. Menu navigation works. No errors in console on hard reload.

## ✅ Phase X: Verification
- [ ] Socratic Gate was respected
- [ ] No purple/violet hex codes 
- [ ] No standard template layouts
- [ ] Manual Check: All Tests Pass
