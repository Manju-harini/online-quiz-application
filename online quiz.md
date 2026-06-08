# Online Quiz Application

## Project Title

**Online Quiz Application**

---

## Problem Statement

Traditional quiz and examination systems are often conducted manually, requiring significant time and effort for creating question papers, evaluating answers, and publishing results. This process can be inefficient, error-prone, and difficult to manage for a large number of participants. There is a need for a web-based system that allows administrators to create quizzes, manage questions, conduct online examinations, and generate instant results. The Online Quiz Application aims to provide an efficient, secure, and user-friendly platform for conducting quizzes and evaluating participants automatically.

---

## Project Objectives

1. To develop a web-based platform for conducting online quizzes.
2. To provide secure user registration and login functionality.
3. To enable administrators to create, update, and manage quizzes.
4. To allow users to attempt quizzes from any location using the internet.
5. To automatically evaluate answers and generate results instantly.
6. To maintain records of quiz attempts and scores.
7. To improve the efficiency and accuracy of quiz management.

---

## Module List

### 1. User Management Module

* User Registration
* User Login and Logout
* Profile Management
* Password Reset

### 2. Admin Management Module

* Admin Login
* Dashboard Management
* User Monitoring

### 3. Quiz Management Module

* Create Quiz
* Update Quiz
* Delete Quiz
* Schedule Quiz

### 4. Question Management Module

* Add Questions
* Edit Questions
* Delete Questions
* Categorize Questions

### 5. Quiz Attempt Module

* Display Questions
* Timer Management
* Answer Submission
* Auto Save Responses

### 6. Result Management Module

* Automatic Evaluation
* Score Calculation
* Result Generation
* Performance Analysis

### 7. Report Module

* User Reports
* Quiz Reports
* Score Reports
* Download Results

---

## Table List

| Table No | Table Name     | Description                                |
| -------- | -------------- | ------------------------------------------ |
| 1        | Users          | Stores user registration and login details |
| 2        | Admins         | Stores administrator information           |
| 3        | Categories     | Stores quiz categories                     |
| 4        | Quizzes        | Stores quiz details                        |
| 5        | Questions      | Stores quiz questions                      |
| 6        | Options        | Stores answer options for questions        |
| 7        | Answers        | Stores correct answers                     |
| 8        | Quiz_Attempts  | Stores quiz participation records          |
| 9        | User_Responses | Stores answers submitted by users          |
| 10       | Results        | Stores quiz scores and results             |

---

## Database Tables Description

### Users

* user_id (PK)
* name
* email
* password
* phone
* created_at

### Admins

* admin_id (PK)
* username
* password

### Categories

* category_id (PK)
* category_name
* description

### Quizzes

* quiz_id (PK)
* title
* category_id (FK)
* total_marks
* duration
* created_by

### Questions

* question_id (PK)
* quiz_id (FK)
* question_text
* marks

### Options

* option_id (PK)
* question_id (FK)
* option_text

### Answers

* answer_id (PK)
* question_id (FK)
* correct_option_id

### Quiz_Attempts

* attempt_id (PK)
* user_id (FK)
* quiz_id (FK)
* start_time
* end_time

### User_Responses

* response_id (PK)
* attempt_id (FK)
* question_id (FK)
* selected_option_id

### Results

* result_id (PK)
* attempt_id (FK)
* score
* percentage
* result_status

---

## Expected Outcome

The Online Quiz Application will provide an efficient and automated platform for conducting quizzes online. It will reduce manual effort, improve evaluation accuracy, provide instant results, and enhance the overall experience for both administrators and users.
