## Student
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
| id  | int  | PRIMARY KEY|
| roll no| varchar(10) | NOT NULL, UNIQUE |
| First name | varchar(100) | NOT NULL |
| Last name | varchar(100) | NOT NULL |
| Gender | varchar(10) | NOT NULL |
| Admission year | int(10) | NOT NULL |
| Date of birth | int(10) | NOT NULL|
| E-mail | varchar(100) | NOT NULL, UNIQUE |
| Phone number | int(10) | NOT NULL, UNIQUE |
| UID | int(10) | NOT NULL, UNIQUE |



## Address
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
 - id
 - address_line_first
 - address_line_second
 - PO
 - city
 - Tehsil
 - Distt
 - State
 - Country
 - PIN

## Courses
- CODE
- Name
- Credits
- Syllabus
- teacher_id
- Books

## Faculty
- id
- first_name
- last_name
- email
- phone_number
- qualification
- code

## Result
- First_term
- Mid_term
- Final_term

## Department
- Computer Science Engineering
- Civil Engineering
- Mechanical Engineering
- Biotechnology Engineering
- Electrical Engineering

## Program
- 

