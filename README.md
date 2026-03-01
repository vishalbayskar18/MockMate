# MockMate
MockInterviewPlatform.

Prompt

Product Name : MockMate


Build a full-stack web application for booking mock interviews using React (frontend) and Node.js with Express (backend) with a REST API and a database (MongoDB or PostgreSQL). The platform must support three user roles: Admin, Interviewer, and Interviewee (Candidate) with role-based access control.

1️⃣ Authentication & Authorization

Implement Signup/Login with JWT-based authentication

Role-based authorization (Admin, Interviewer, Interviewee)

Email verification for new users

Admin approval workflow before users become active

Password hashing and secure session handling

2️⃣ User Roles & Capabilities
✅ Admin Panel

Approve or reject onboarding requests of Interviewers and Interviewees

View all users with filters (role, status, active/inactive)

Block, unblock, activate, deactivate users

Manage interview categories:

Technical

System Design

Behavioral

HR

View all scheduled interviews

Cancel or reschedule interviews if needed

Dashboard analytics:

Total users

Total interviews completed

Upcoming interviews

Daily/weekly interview count

Manage global settings:

Slot duration

Cancellation window

Interview rules & guidelines

✅ Interviewer Dashboard

Profile creation:

Name

Skills

Years of experience

Current company

Short bio

LinkedIn/GitHub links

Select interview types they can conduct:

Technical

System Design

Behavioral

HR

Create, edit, delete availability slots:

Date

Start time

End time

Timezone

Prevent overlapping or duplicate slots

View upcoming interviews

Accept/reject interview bookings (configurable auto-accept)

Join interview using meeting link (Zoom / Google Meet / WebRTC placeholder)

Submit structured feedback after interview:

Communication

Technical depth

Problem solving

Suggestions

View past interviews and ratings

✅ Interviewee (Candidate) Dashboard

Profile creation:

Name

Target role

Experience level

Skills

Resume upload

Browse interviewers with filters:

Interview type

Skills

Experience

Ratings

View available time slots

Book an interview

Cancel or reschedule within allowed time window

Receive notifications (email + in-app)

Join interview via meeting link

Submit feedback and rating for interviewer

View interview history and feedback

3️⃣ Booking & Slot Management

Interviewers create availability slots

Interviewees book open slots

Prevent double booking

Lock slot when booked

Status flow:

Available → Booked → Completed / Cancelled

Admin override for any booking

4️⃣ Notifications

Email + in-app notifications for:

Account approval

Booking confirmation

24-hour and 1-hour reminders

Cancellations / reschedules

5️⃣ Frontend (React)

Responsive UI (desktop + mobile)

Pages:

Landing page

Signup/Login

Admin Dashboard

Interviewer Dashboard

Interviewee Dashboard

Browse Interviewers

Booking page

Profile page

My Interviews

Feedback page

Clean modern UI

Form validation

Loading & error states

6️⃣ Backend (Node.js + Express)

REST APIs:

Auth

Users

Slots

Bookings

Feedback

Admin actions

Middleware for:

JWT verification

Role checking

Input validation

Modular folder structure

Environment variable config

Seed script for demo users

7️⃣ Database Schema

Create collections/tables for:

Users

Roles

InterviewerProfiles

IntervieweeProfiles

Slots

Bookings

Feedback

Notifications

8️⃣ Security & Quality

JWT authentication

Password hashing

API rate limiting

Input validation

Basic logging

Error handling

Prevent unauthorized access

9️⃣ Future-Ready (Keep hooks for later)

Payments

Subscription plans

Video recording

AI feedback summary

Resume review

Coding interview environment



