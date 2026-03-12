Dance Class Tracker
Overview

Dance Class Tracker is a responsive web application designed to help dancers and instructors organize and manage their dance classes. Users can create, edit, delete, and view class entries while keeping track of details such as dance style, instructor, location, and notes.

The application uses secure user authentication and a cloud database so each user can access and manage their own classes from any device. This project demonstrates modern web development practices including authentication, cloud data storage, responsive design, and dynamic JavaScript functionality.

Features
User Authentication

Users can create an account, log in, and log out securely using Firebase Authentication. Sessions persist across page refreshes so users remain logged in until they sign out.

Add Classes

Users can create new dance class entries by filling out a form with information such as class name, style, instructor, date, location, and notes.

Edit Classes

Existing classes can be updated if information changes.

Delete Classes

Users can remove classes they no longer want to track.

Filter and Search

Classes can be filtered by dance style or instructor to help users quickly find specific entries.

Sort Classes

Users can organize classes by date or dance style.

User Profile

Each authenticated user has their own set of stored classes, ensuring data is private and separated between users.

Theme Preference

The application includes a light/dark theme toggle that saves the user’s preference.

Data Storage

Class data is stored in the cloud using Supabase. Each authenticated user has their own collection of dance classes, allowing them to securely store and manage their information.

Security rules ensure that users can only read and modify their own data.

Example data structure:

users
  └── userID
        └── classes
              └── classID
                    className: "Hip Hop Technique"
                    style: "Hip Hop"
                    instructor: "Alex"
                    date: "2026-03-15"
                    location: "Studio A"
                    notes: "Focus on isolations"
Technologies Used

HTML

CSS

JavaScript (Vanilla JS)

Firebase Authentication for user login and account management

Firebase Firestore for cloud database storage

Git and GitHub for version control

GitHub Pages for deployment

Responsive Design

The application is designed to work on both desktop and mobile devices. Using responsive CSS techniques, the layout adapts to different screen sizes to provide a consistent and user-friendly experience.

Features include:

Flexible layouts using Flexbox and CSS Grid

Mobile-friendly navigation

Readable card-based class displays

Project Structure
dance-class-tracker
│
├── index.html
├── styles.css
├── script.js
├── firebase.js
└── README.md
Deployment

The application is deployed using GitHub Pages. The live version of the project can be accessed through the repository’s deployment link.

Future Improvements

Possible enhancements for future versions include:

Calendar view of dance classes

Class attendance tracking

Instructor profiles

Notifications for upcoming classes

Data visualizations of class activity

Author

Created as part of a web development mid-term project demonstrating authentication, cloud databases, and responsive front-end development.
