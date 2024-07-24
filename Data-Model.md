## Student
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
| id  | int  | PRIMARY KEY |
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
| id | int | PRIMARY KEY |
| Roll no. | int(10) | NOT NULL, UNIQUE |
| Address line first | varchar(100) | NOT NULL |
| Address line second | varchar(100) | NOT NULL |
| Post Office | varchar(100) | NOT NULL |
| City | varchar(100) | NOT NULL |
| Tehsil | varchar(100) | NOT NULL |
| Distt | varchar(100) | NOT NULL |
| State | varchar(100) | NOT NULL |
| Country | varchar(100) | NOT NULL |
| PIN CODE | varchar(10) | NOT NULL |


## Courses
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
| CODE | varchar(10) | NOT NULL, UNIQUE |
| Name | varchar(100) | NOT NULL |
| Credits | int(10) | NOT NULL |
| Books | varchar(100) | NOT NULL |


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

