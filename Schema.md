## Users Table

| Column Name     	|   Type  	| Validations                    	|
|-----------------	|:-------:	|--------------------------------	|
| user_id         	| integer 	| not null, unique, (auto index) 	|
| password_digest 	|  string 	| not null, unique               	|
| session_token   	|  string 	| not null, unique, index        	|
| email/username  	|  string 	| not null, unique, index        	|
| fname           	|  string 	| not null                       	|
| lname           	|  string 	| not null                       	|
| funds available 	|  float  	| not null                       	|

***

## Portfolios Table

| Column Name  	| Type    	| Validations                    	|
|--------------	|---------	|--------------------------------	|
| portfolio_id 	| integer 	| not null, unique, (auto index) 	|
| user_id      	| integer 	| not null, index                	|
| stock_id      | integer 	| not null, index                	|

***

## Stocks Table

| Column Name  	| Type    	| Validations                    	|
|--------------	|---------	|--------------------------------	|
| stock_id     	| integer 	| not null, unique, (auto index) 	|
| ticker       	| string  	| not null, unique, index        	|
| company_name 	| string  	| not null, unique               	|

***

## Transactions Table

| Column Name      	| Type     	| Validations                    	|
|------------------	|----------	|--------------------------------	|
| transaction_id   	| integer  	| not null, unique, (auto index) 	|
| transaction_date 	| datetime 	| not null, index                	|
| transaction type 	| string   	| not null                       	|
| shares           	| integer  	| not null                       	|
| price            	| float    	| not null                       	|
| portfolio_id     	| integer  	| not null, index                	|
| stock_id         	| integer  	| not null, index                	|

***

## Watchlist Table

| Column Name  	| Type    	| Validations            	|
|--------------	|---------	|------------------------	|
| watchlist_id 	| integer 	| not null, (auto index) 	|
| user_id      	| integer 	| not null, index        	|
| stock_id     	| integer 	| not null               	|