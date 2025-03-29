## File structure

### /planning_documents

Vision statement, user stories, big stories, etc.

### /src

* academic_manager: Django backend
* classroom-app: React + Vite frontend

### /src/academic_manager

Each folder is a separate app or model for the database (assignments, classroom, etc). Each has their own serializer.py and views.py which controls how the data is communicated through the REST api. The second academic_manager subfolder contains settings for project as well as urls for the API.

### /src/classroom-app

* components: contains smaller component pieces for easy re-use
* services: manages communication with backend API
* protected routes: components to manage authentication for certain pages

### /requirements.txt

List of python packages required for Django

### FORMARKING.md

Explanation of how to get the SQLite DB setup using a script.

## Packages

### Frontend

* Framework: React
* Build Tool: Vite 
* Styling: Tailwind CSS
* Routing: React-router

### Backend

* Web Framework: Django
* Django REST API
* Database: SQLite

## Changelog

* Updated Django DB to support assignments, grades, classrooms, and more
* Added working login-logout
* Updated frontend UI for gamification features