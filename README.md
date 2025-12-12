# TeamTasks - Collaborative Task Management Application

A web-based task management system for teams to organize, assign, and track project work with role-based access control and real-time collaboration features.

## Overview

TeamTasks provides a centralized platform where teams can create projects, assign tasks, track progress, and manage team collaboration. Built with Laravel framework, it emphasizes data integrity, security, and user experience.

## Problem It Solves

Teams typically struggle with:
- Scattered task information across email and messaging apps
- Unclear task ownership and deadlines
- Difficulty tracking project progress
- Inconsistent status updates
- Limited visibility into team workload

TeamTasks centralizes task management into a single, organized system.

## Key Features

- User authentication and authorization system with role-based access control
- Create and organize projects with multiple team members
- Create, assign, and manage tasks within projects with deadline tracking
- Task status workflow (To Do, In Progress, Done)
- Task filtering and search by status, assignee, or deadline
- Interactive dashboard showing task overview, due dates, and team workload
- Real-time task status updates and notifications
- Team collaboration with comments and task discussions
- Responsive design optimized for desktop and mobile devices

## Technology Stack

Backend:
- PHP with Laravel web framework
- MVC architecture for clean separation of concerns
- Eloquent ORM for database interactions

Database:
- MySQL relational database
- Normalized schema for users, projects, tasks, and team relationships

Frontend:
- Bootstrap framework for responsive UI components
- JavaScript with AJAX for real-time updates without page reloads
- Blade templating engine for dynamic HTML rendering

Additional:
- Git for version control
- Laravel migrations for database schema management

## System Architecture

The application follows Laravel's MVC pattern:

1. Models: User, Project, Task, Team with defined relationships
2. Controllers: Handle business logic for authentication, project management, task CRUD operations
3. Views: Blade templates for rendering dynamic pages with Bootstrap styling

Data flows through REST-style routes with middleware handling authentication and authorization at each step.

## How It Works

1. Users register and create an account
2. Users create projects and invite team members
3. Project members create tasks with descriptions, assignees, and deadlines
4. Tasks move through workflow states (To Do → In Progress → Done)
5. Assignees update task status; system logs all changes
6. Dashboard provides real-time overview of all tasks and team progress
7. Users filter tasks by status, due date, or assignee for focused work

## Current Status

Core functionality complete including user management, project and task CRUD operations, role-based access control, and dashboard visualization. Actively developing additional collaboration and reporting features.

## Use Cases

- Small to medium-sized teams needing centralized task management
- Projects requiring clear task ownership and deadline tracking
- Organizations implementing agile workflows
- Remote teams coordinating work across distributed locations
- Internal team projects and sprint planning
