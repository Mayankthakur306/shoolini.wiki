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
| address_line first | varchar(100) | NOT NULL |
| address_line second | varchar(100) | |
| post_Office | varchar(100) |  |
| city | varchar(100) | NOT NULL |
| tehsil | varchar(100) |  |
| distt | varchar(100) |  |
| state | varchar(100) | NOT NULL |
| country | varchar(100) | NOT NULL |
| PIN CODE | varchar(10) | NOT NULL |


## Courses
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
| id | int | PRIMARY KEY |
| code| varchar(10) | NOT NULL, UNIQUE |
| name| varchar(100) | NOT NULL |
| credits| int(2) | NOT NULL |


## Faculty
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
| id | int | PRIMARY_KEY |
| code| varchar(10) | NOT NULL, UNIQUE |
| first_name | varchar(100) | NOT NULL |
| last_name | varchar(100) |  |
| e-mail | varchar(100) | NOT NULL, UNIQUE |
| phone_number | int(10) | NOT NULL, UNIQUE |



## Result
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
| first_Term | int(10) | NOT NULL |
| mid_Term | int(10) | NOT NULL |
| final_Term | int(10) | NOT NULL |


## Department
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
| id | int | PRIMARY_KEY |
| name | varchar(100) | NOT NULL |
| description | varchar(100) | NOT NULL |




## Program
| Attribute | Data Type | Constraints | 
| ------------- | ------------- | ---------- |
| id | int(10) | PRIMARY_KEY |
| code | varchar(100) | NOT NULL |
| name | varchar(100) | NOT NULL |



