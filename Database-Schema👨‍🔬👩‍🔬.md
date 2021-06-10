# User

|   Column Name   	| Data Type 	|    Details   	|
|:---------------:	|:---------:	|:------------:	|
|    first_name   	|   string  	|   nullable   	|
|    last_name    	|   string  	|   nullable   	|
|     location    	|   string  	|   nullable   	|
|      email      	|   string  	| non-nullable 	|
| hashed_password 	|   string  	| non-nullable 	|
|     pen_name    	|   string  	| non-nullable 	|
| profile_picture 	|   string  	|   nullable   	|

# Post

|  Column Name 	| Data Type 	|    Details   	|
|:------------:	|:---------:	|:------------:	|
|     title    	|   string  	| non-nullable 	|
| body_content 	|   string  	| non-nullable 	|
|    user_id   	|  integer  	|  foreign-key 	|
|  created_at  	| date time 	|    default   	|
|  updated_at  	| date time 	|    default   	|

# Comment

|  Column Name 	| Data Type  	|    Details   	|
|:------------:	|:----------:	|:------------:	|
| comment_body 	|   string   	| non-nullable 	|
|    user_id   	|   integer  	|  foreign-key 	|
|    post_id   	|   integer  	|  foreign-key 	|

# Post Like
| Column Name 	| Data Type 	|   Details   	|
|:-----------:	|:---------:	|:-----------:	|
|   user_id   	|  integer  	| foreign-key 	|
|   post_id   	|  integer  	| foreign-key 	|

# Photo
| Column Name 	| Data Type 	|   Details   	|
|:-----------:	|:---------:	|:-----------:	|
|  media_url  	|   string  	| foreign-key 	|
|   post_id   	|  integer  	| foreign-key 	|
