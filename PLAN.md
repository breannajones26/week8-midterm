# Dance Class Tracker – Project Plan

## Project Overview

Dance Class Tracker is a web application designed to help dancers and instructors organize and manage their dance classes. Users can log in to their account and create, edit, delete, and view dance class entries while keeping track of important information such as dance style, instructor, location, and notes.

The application uses authentication and a cloud database so that each user can securely store and manage their own dance classes.

---

# Goals

The goal of this project is to build a functional web application that demonstrates:

* User authentication
* Cloud-based data storage
* CRUD functionality
* Responsive design
* Clean and maintainable JavaScript code
* Deployment to a live production environment

---

# Target Users

* Dance students tracking their classes
* Dance instructors organizing lessons
* Studio members managing their schedules

---

# Tech Stack

Frontend

* HTML
* CSS
* JavaScript (Vanilla JS)

Backend Services

* Firebase Authentication (user login and accounts)
* Firebase Firestore (cloud database)

Tools

* Git for version control
* GitHub for repository hosting
* GitHub Pages for deployment

---

# Data Model

Each user will have their own set of dance classes stored in the database.

Example structure:

users
└── userId
└── classes
└── classId
- className
- style
- instructor
- date
- location
- notes

Each class entry includes:

* id
* className
* style
* instructor
* date
* location
* notes

---

# Core Features

## 1. User Authentication

Users can:

* Sign up
* Log in
* Log out

Sessions persist so users remain logged in after refreshing the page.

---

## 2. Create Dance Classes

Users can add a new class by filling out a form including:

* class name
* dance style
* instructor
* date
* location
* notes

---

## 3. Edit Dance Classes

Users can update existing class entries if details change.

---

## 4. Delete Dance Classes

Users can remove classes they no longer want to track.

---

## 5. Filter Classes

Users can filter classes by:

* dance style
* instructor

This helps quickly locate specific classes.

---

## 6. Sort Classes

Users can sort their classes by:

* date
* dance style

---

## 7. Theme Preference

Users can toggle between light and dark themes. The preference is saved so it remains after refreshing the page.

---

# Responsive Design Plan

The application will support both desktop and mobile devices.

Design approach:

Desktop

* multi-column layout
* class cards displayed in grid

Mobile

* single column layout
* stacked class cards
* simplified navigation

Responsive tools used:

* Flexbox
* CSS Grid
* media queries

---

# Application Pages

Login / Sign Up Page
Allows users to authenticate before accessing the app.

Dashboard
Displays the user’s list of dance classes.

Add/Edit Class Form
Form used to create or modify class entries.

Class Cards
Displays class information with edit and delete options.

---

# Security Considerations

Firestore security rules will ensure:

* Users can only access their own data
* Unauthorized users cannot read or write class data

---

# Deployment Plan

The application will be deployed using GitHub Pages.

Steps:

1. Push project to GitHub repository
2. Enable GitHub Pages
3. Deploy the application to a public URL

The final version will be fully functional in production with no console errors.

---

# Future Enhancements

Possible future improvements include:

* Calendar view for classes
* Notifications for upcoming classes
* Attendance tracking
* Data visualizations showing class activity
* Instructor rating system

---

# Development Process

1. Set up project structure
2. Implement authentication
3. Connect Firestore database
4. Build CRUD class features
5. Implement filtering and sorting
6. Add responsive design
7. Test functionality and fix bugs
8. Deploy the application
