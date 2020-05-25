| Column Name     	|   Type  	| Validations                    	|
|-----------------	|:-------:	|--------------------------------	|
| user_id         	| integer 	| not null, unique, (auto index) 	|
| password_digest 	|  string 	| not null, unique               	|
| session_token   	|  string 	| not null, unique, index        	|
| email/username  	|  string 	| not null, unique, index        	|
| fname           	|  string 	| not null                       	|
| lname           	|  string 	| not null                       	|
| funds available 	|  float  	| not null                       	|


