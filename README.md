# Academic Registration System(ARS)
## 1. The business logic and roles
## 1.1 Admin
The Admin is responsible for overall system management and maintenance, including user management, course management, and system monitoring.
### A. Admin's Business
##### A.1 User Management
- add, delete, and modify users (including Teachers and Students).
- View all user information.
- Assign roles to users (Student, Faculty).
##### A.2 Course Management:
- Add, modify, and delete courses.
- Assign teachers to courses.
- Manage course prerequisites.
- View student registration statistics (number of students enrolled).
##### A.3 System Monitoring:
- View system logs.
- Generate reports (such as enrollment statistics, course distribution, etc.).
### B. Admin's Business Logic
- Admin can directly manipulate user and course records in the database.
- When adding a course, check if the course already exists.
- Deleting a course requires ensuring no students are enrolled, otherwise, notify relevant students and teachers.
- Modifying user roles must be validated (only allowing roles like Student, Faculty, and Admin).

## 1.2. Faculty (Teacher)
The Faculty (Teacher) is mainly responsible for course management and student academic guidance.
### A. Faculty's Business
#### A.1 Course Management:
- Create course requests (subject to admin approval).
- Modify the content of the courses they are teaching (e.g., course description, schedule, etc.).
- View the list of students registered for their courses.
- Set grading policies or exam schedules for their courses.
#### A.2 Student Management:
- View the registration details of students in the courses they teach.
- Grade students’ coursework.
- Remove students from the course if necessary (e.g., for policy violations).
### B. Faculty's Business Logic
- Faculty can only manage courses they are assigned to.
- When grading, the system checks if the student has completed the required coursework.
- Removing students from a course requires providing a reason and logging the action for review by the admin.

## 1.3. Student
The Student mainly interacts with the system to register for courses, view their registered courses, and manage their academic progress.
### A. Student's Business
#### A.1 Course Registration:
- View available courses and check prerequisites.
- Register for eligible courses.
- Drop a course before the registration deadline.
#### A.2 Course Viewing:
- View their registered courses and course statuses (e.g., grades, completion status).
- View course grading policies or exam schedules.
#### A.3 Academic Progress Management:
- Check completed credits and remaining requirements for graduation.
- View their academic history (completed courses and grades).

### B Student's Business Logic
- When registering, check if all prerequisites are met.
- Only one course per time slot can be registered.
- Dropping courses is only allowed within the registration window.

## 2. Role Interaction Table
| Action|Admin|Faculty|Student|
|-------|----|----|-|
| Add/Delete User|✅|❌|❌|
|Add/Modify/Delete Course|✅|Apply for admin approval|View/Register/Drop Courses|
|Manage Course Prerequisites|✅|Apply for admin approval|❌|
|View Student Registration|✅|✅|❌|
|View Course Registration|✅|✅|✅|
|Modify Course Content|✅|✅| ❌ |
|View/Modify Student Grades|❌|✅| View Grades| 
|Generate Reports|✅|❌| ❌ |

## 3. Specific Business Logic Examples
### 3.1 Student Registration Logic:
- Student submits a registration request.
- System checks:
  - If prerequisites are met.
  - If the course is full.
  - If the student is already registered for another course at the same time.
- If all checks pass, the course is registered; otherwise, an error is returned with the reason.

### 3.2 Faculty Grading Logic:
- Faculty logs in and selects a course.
- They view the student list for their course.
- Faculty assigns grades to each student and submits them.
- The system logs the grading actions.

### 3.3 Admin Deleting a Course:
- Admin selects the course to delete.
- The system checks if students are enrolled.
- If students are enrolled, they cannot directly delete the course. Admin must notify students to drop the course.
- Once all students have dropped the course, the admin can delete it.

## 4. Extended Functionality Suggestions
- Notification System:
  - Students receive notifications when they successfully register or when a course is canceled.
  - Faculty receive notifications when there are changes to the courses they teach.
- Approval Workflow:
  - Faculty submit course requests, which need admin approval.
  - Special courses require student registration approval (e.g., for senior students).

## 5.Final Thoughts
  - Admin: Manages system-wide configurations, courses, users, and reports.
  - Faculty: Manages courses, grades students, and interacts with students in their classes.
  - Student: Registers for courses, views academic progress, and interacts with course materials.


------------------------------------------------------------------------

## Start backend service
```bash
./mvnw spring-boot:run
```


## Start frontend
### 1. Install dependencies
```bash
npm install
```

### 2. Start frontend
```bash
npm start
```
