# Dance Class Tracker – Development Transcript Highlights

## Project Overview

For this project, I built a small web application called **Dance Class Tracker**. The goal of the app is to help dancers log and keep track of the classes they take. I built the project using **HTML, CSS, and vanilla JavaScript**, focusing on making the features reliable and easy to use rather than overly complex.

While developing the app, I used AI to help review the code, identify bugs, and suggest improvements to make the application more stable and secure.

---

# Core Requirements Implemented

## 1. Data Persistence (localStorage)

One of the main requirements for the project was storing data so it wouldn’t disappear when the page refreshes. I used **localStorage** to save the user’s dance class entries.

Instead of storing everything as one long string, I stored the data as a **JSON array**, which made it much easier to add, edit, and delete classes.

To keep things organized, I created two helper functions:

* `getClasses()` – retrieves all saved classes from localStorage
* `saveClasses(classes)` – saves the updated classes array back to localStorage

These functions made the rest of the code much cleaner because the storage logic was handled in one place.

---

## 2. Class Data Model

Each dance class entry contains several pieces of information so users can easily remember details about the class.

Example structure:

```javascript
{
  id: "unique-id",
  className: "Contemporary",
  instructor: "Maria Santos",
  date: "2026-03-09",
  location: "Downtown Dance Studio",
  notes: "Worked on floor work and transitions"
}
```

This structure allowed the app to consistently manage and display class information.

---

## 3. Adding a Class

Users can log a new class using a form. I designed the form to capture the main information someone would want to remember about a dance class.

The form includes:

* Class name (dropdown with 14 dance styles)
* Instructor name
* Date of the class
* Location
* Optional notes

Once submitted, the class gets saved and immediately appears in the class list.

---

## 4. Viewing Saved Classes

All saved classes are displayed as **cards** in the main content area.

Each card shows:

* the dance style
* instructor name
* location
* notes
* class date

Classes are automatically sorted so that the **newest classes appear first**, which makes it easier to see the most recent activity.

---

## 5. Editing and Deleting Classes

Each class card includes options to **edit or delete** the entry.

When editing a class:

* a modal form opens
* the existing information is pre-filled
* users can update any field and save the changes

For deleting, a confirmation dialog appears to prevent accidental removal.

All changes are saved immediately to localStorage.

---

# Authentication System

To expand the project beyond the basic requirements, I implemented a simple **authentication system**.

Users can:

* Sign up with a username and password
* Log in to access their classes
* Log out from the application

I also added **session persistence**, so users remain logged in even if they refresh the page.

Key authentication functions include:

```javascript
signup(username, password)
login(username, password)
logout()
getCurrentUser()
checkAuthState()
```

These functions manage the login process and update the interface depending on whether a user is logged in or not.

---

# Responsive Design

I designed the layout so it works on **both desktop and mobile devices**.

The layout adjusts depending on screen size using responsive CSS.

### Breakpoints

| Screen Size | Width     | Description                    |
| ----------- | --------- | ------------------------------ |
| Desktop     | 769px+    | Centered layout with container |
| Tablet      | 481–768px | Slightly smaller layout        |
| Mobile      | 320–480px | Stacked layout                 |
| Small       | <320px    | Compact text and spacing       |

### Mobile Improvements

For mobile devices I added:

* stacked headers
* larger buttons for easier tapping
* full-width forms
* vertically stacked card layouts
* full-screen modal forms

These changes make the app easier to use on a phone.

---

# Code Review and Bug Fixes

During development, I asked AI to review my code and help identify possible bugs or issues. Several improvements came out of that review.

### Major Issues Found

| Issue                        | Severity | Fix Applied                                 |
| ---------------------------- | -------- | ------------------------------------------- |
| XSS vulnerability            | Critical | Added `escapeHtml()` to sanitize user input |
| Classes shared between users | Critical | Created user-specific storage keys          |
| Date timezone bug            | Medium   | Adjusted date parsing to use local time     |
| Deprecated `substr()` usage  | Medium   | Replaced with `substring()`                 |
| Missing error handling       | Medium   | Added try/catch around localStorage calls   |
| Missing validation           | Minor    | Added input validation and trimming         |

These fixes made the application much more stable and secure.

---

# Security Improvements

To prevent potential security issues, I added a function that escapes HTML before displaying user input.

```javascript
function escapeHtml(text) {
  const div = document.createElement('div');
  div.textContent = text;
  return div.innerHTML;
}
```

This prevents users from injecting HTML or scripts into the application.

I also created a function that ensures each user’s classes are stored separately.

```javascript
function getClassesKey() {
  const user = getCurrentUser();
  return user ? `dct_classes_${user.id}` : STORAGE_KEY;
}
```

---

# Filtering and Sorting

To make the class list easier to navigate, I added filtering and sorting options.

Users can filter by:

* dance style
* instructor

Users can also sort classes by:

* newest date
* oldest date
* style (A–Z)
* instructor name (A–Z)

Filter dropdowns automatically update based on the classes that exist.

---

# Edge Cases Handled

While testing the app, I tried several different user actions to see where the app might break.

Some examples included:

* submitting forms with missing data
* deleting a class while filters are active
* editing a class that was already removed
* displaying entries with missing dates

I added checks and fallback values so the app would not crash in these situations.

Example:

```javascript
function formatDate(dateString) {
  if (!dateString || typeof dateString !== 'string') {
    return 'No date';
  }
}
```

---

# Production Reliability Improvements

To improve reliability, I added additional validation rules.

| Field      | Validation           |
| ---------- | -------------------- |
| Instructor | Required, trimmed    |
| Location   | Optional             |
| Notes      | Optional             |
| Username   | Minimum 2 characters |
| Password   | Minimum 4 characters |

I also added error handling for localStorage operations to prevent crashes if storage fails.

---

# Accessibility Improvements

I added several accessibility attributes to make the interface easier to use for assistive technologies.

Examples include:

* `aria-label` for buttons
* `aria-required` for required form inputs
* modal dialog roles
* labeled dropdown filters

---

# Tech Stack

This project was built using:

* HTML5 for structure
* CSS3 for styling and responsive layout
* Vanilla JavaScript for application logic
* localStorage for client-side data storage

No frameworks were used so that I could focus on understanding the core JavaScript functionality.

---

# File Structure

```
dance-class-tracker/
├── index.html
├── styles.css
├── script.js
├── PLAN.md
├── README.md
└── TRANSCRIPT-HIGHLIGHTS.md
```

---

# How to Run

1. Open `index.html` in any browser
2. Create a user account
3. Start logging dance classes

No server or build tools are required.
}
```

### 3. Add Class Entry
Form fields include:
- Class Name (dropdown with 14 dance styles)
- Instructor Name (text input)
- Date (date picker)
- Location (text input)
- Notes (textarea)

### 4. View Saved Classes
- Classes displayed as cards
- Sorted by date (newest first)
- Shows class name badge, instructor, location, and notes

### 5. Edit/Delete Entries
- Edit button opens pre-filled form modal
- Delete button with confirmation dialog
- Changes persist in localStorage

### 6. Basic UI Layout
- Header with app title and Add Class button
- Navigation tabs: Classes, Instructors, Styles
- Content area for displaying logged classes
- Modal form for adding/editing

---

## Authentication System

### Features Added
- **Sign Up**: Create account with username/password
- **Login**: Access existing account
- **Logout**: Button in header to sign out
- **Session Persistence**: Stay logged in after page refresh

### Auth Functions
```javascript
signup(username, password)  // Create new account
login(username, password)   // Login existing user
logout()                    // Clear current session
getCurrentUser()            // Get logged-in user
checkAuthState()            // Update UI based on auth
```

---

## Responsive Design

### Breakpoints
| Screen Size | Width | Description |
|-------------|-------|-------------|
| Desktop | 769px+ | Centered container with shadow |
| Tablet | 481-768px | Full-width, smaller modal |
| Mobile | 320-480px | Stacked layout, larger touch targets |
| Small | <320px | Compact fonts and padding |

### Mobile Optimizations
- Stacked header with full-width buttons
- 16px font on inputs (prevents iOS zoom)
- Full-width form buttons
- Vertically stacked class card headers
- Full-screen modal with scrolling

---

## Code Review & Bug Fixes

### Issues Identified & Fixed

| Issue | Severity | Fix Applied |
|-------|----------|-------------|
| **XSS Vulnerability** | Critical | Added `escapeHtml()` function to sanitize all user input before rendering |
| **Shared Classes Across Users** | Critical | Made storage user-specific with `getClassesKey()` function |
| **Timezone Date Bug** | Medium | Fixed date parsing to use local time instead of UTC |
| **Deprecated `substr()`** | Medium | Replaced with `substring()` |
| **No localStorage Error Handling** | Medium | Added try/catch blocks to all localStorage operations |
| **Empty Instructor Validation** | Minor | Added validation after trim in form submission |
| **Username Validation** | Minor | Added minimum 2 character requirement on signup |
| **Login Validation** | Minor | Added checks for empty username/password fields |

### Security Functions Added
```javascript
// Prevents XSS attacks by escaping HTML characters
function escapeHtml(text) {
  const div = document.createElement('div');
  div.textContent = text;
  return div.innerHTML;
}

// Returns user-specific storage key for class data
function getClassesKey() {
  const user = getCurrentUser();
  return user ? `dct_classes_${user.id}` : STORAGE_KEY;
}
```

### Date Timezone Fix
```javascript
// Before (buggy - could show wrong date in some timezones)
const date = new Date(dateString);

// After (fixed - parses as local date)
const [year, month, day] = dateString.split('-');
const date = new Date(year, month - 1, day);
```

### Error Handling Pattern
```javascript
function saveClasses(classes) {
  try {
    localStorage.setItem(key, JSON.stringify(classes));
  } catch (e) {
    console.error('Error saving classes:', e);
    alert('Unable to save. Storage may be full.');
  }
}
```

---

## Filtering & Sorting

### Filter Options
| Filter | Description |
|--------|-------------|
| **By Style** | Dropdown populated with styles from user's classes |
| **By Instructor** | Dropdown populated with instructors from user's classes |
| **Clear Filters** | Button appears when filters are active |

### Sort Options
| Option | Description |
|--------|-------------|
| Date (Newest First) | Default sort order |
| Date (Oldest First) | Chronological order |
| Style (A-Z) | Alphabetical by class type |
| Instructor (A-Z) | Alphabetical by instructor name |

### Filter Functions
```javascript
getFilteredClasses()      // Returns filtered + sorted classes
populateFilterDropdowns() // Updates filter options dynamically
clearFilters()            // Resets all filters to default
hasActiveFilters()        // Checks if any filters are active
```

---

## Edge Cases Handled

### User Action Testing
| Action | Edge Case | Fix Applied |
|--------|-----------|-------------|
| **Add Class** | Empty date field | JS validation added |
| **Edit Class** | Class deleted before save | Error message shown |
| **Delete Class** | Double-click on button | Button disabled during operation |
| **Filter** | Filtered value deleted | Auto-clears invalid filters |
| **Date Display** | null/undefined date | Returns "No date" instead of crashing |

### formatDate Null Safety
```javascript
function formatDate(dateString) {
  // Handle null/undefined/empty date
  if (!dateString || typeof dateString !== 'string') {
    return 'No date';
  }
  // ... rest of function
}
```

### Modal Initialization
```javascript
// Modal elements initialized after DOM ready (not at module level)
let modal, form, modalTitle;

function initModalElements() {
  modal = document.getElementById('classModal');
  form = document.getElementById('classForm');
  modalTitle = document.getElementById('modalTitle');
}
```

---

## Production Reliability Improvements

### Input Validation
| Field | Max Length | Validation |
|-------|------------|------------|
| Instructor | 100 chars | Required, trimmed |
| Location | 200 chars | Optional, trimmed |
| Notes | 1000 chars | Optional, trimmed |
| Username | - | Min 2 characters |
| Password | - | Min 4 characters |

### Data Safety
```javascript
// Array type verification when parsing localStorage
const classes = JSON.parse(data);
if (!Array.isArray(classes)) {
  console.error('Classes data is not an array');
  return [];
}

// escapeHtml handles null/undefined
function escapeHtml(text) {
  if (text === null || text === undefined) {
    return '';
  }
  // ... rest of function
}
```

### Accessibility (WCAG)
| Element | Attribute Added |
|---------|-----------------|
| Buttons | `aria-label` |
| Required inputs | `aria-required="true"` |
| Modal | `role="dialog"`, `aria-modal="true"` |
| Filter dropdowns | `aria-label` |

### Auto-Reset Features
- Filters reset on logout (prevents stale data for next user)
- Invalid filters auto-clear after deleting classes
- Filter dropdowns rebuild on each render

---

## Tech Stack
- **HTML5** - Semantic markup with ARIA accessibility
- **CSS3** - Variables, Flexbox, responsive design
- **Vanilla JavaScript** - No frameworks
- **localStorage** - Client-side data persistence

---

## File Structure
```
dance-class-tracker/
├── index.html          # Main HTML page
├── styles.css          # All styles with responsive breakpoints
├── script.js           # App logic, auth, localStorage
├── PLAN.md             # Feature plan and data model
├── README.md           # Setup instructions
└── TRANSCRIPT-HIGHLIGHTS.md  # This file
```

---

## How to Run
1. Open `index.html` in any web browser
2. Create an account (Sign Up)
3. Start logging dance classes

No server or build tools required.
