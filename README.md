# Student Task Manager

**Student Name:** Hannah Kim Manalo  
**Course and Section:** BSIT - [SECTION]  
**Subject:** Web System and Technologies 2

## Project Description
A web app that helps students organize tasks, set priorities, track study hours, and monitor their progress.

## Technologies Used
- Laravel (PHP)
- Vue.js 3
- Vite
- HTML, CSS, JavaScript
- Git and GitHub

## Features
- Add, complete, undo, and delete tasks
- Priority levels and study hours
- Progress summary
- Tasks stay saved after refreshing the page
- Filter (All, Pending, Done) and search tasks
- Clear completed tasks, with confirmation before deleting

## How to Run
1. `composer install` and `npm install`
2. Copy `.env.example` to `.env`
3. `php artisan key:generate` and `php artisan migrate`
4. Run `npm run dev` and `php artisan serve` in two terminals
