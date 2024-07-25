## Student
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
| id  | int  | PRIMARY KEY |
| roll_no| varchar(10) | NOT NULL, UNIQUE |
| first_name | varchar(100) | NOT NULL |
| last_name | varchar(100) | NOT NULL |
| gender | varchar(10) | NOT NULL |
| date_of_birth | int(10) | NOT NULL|
| email | varchar(100) | NOT NULL, UNIQUE |
| phone_number | int(10) | NOT NULL, UNIQUE |
| uid| int(10) | NOT NULL, UNIQUE |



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
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
| id | int(10) | NOT NULL, UNIQUE |
| First name | varchar(100) | NOT NULL |
| Last name | varchar(100) | NOT NULL |
| E-mail | varchar(100) | NOT NULL, UNIQUE |
| Phone number | int(10) | NOT NULL, UNIQUE |
| Qualification | varchar(500) | NOT NULL |
| CODE | int(10) | NOT NULL, UNIQUE |


## Result
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
| First Term | int(10) | NOT NULL |
| Mid Term | int(10) | NOT NULL |
| Final Term | int(10) | NOT NULL |


## Department
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
| id | int(10) | NOT NULL, UNIQUE |
| Name | varchar(100) | NOT NULL |




## Program
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
| id | int(10) | NOT NULL, UNIQUE |
| Name | varchar(100) | NOT NULL |
| Specialization | varchar(100) | NOT NULL |

