           ___ Boards___

| t.string    "title"       | null: false |
|---------------------------|-------------|
| t.text      "description" | null: false |
| t.integer   "team_id"     | null: false |
| t.date      "due_date"    | null: false |
| t.datetime  "created_at"  | null: false |
| t.datetime  "updated_at"  | null: false |
   



              ___Cards____

|  t.string    	|    task       | null: false 	| 	
|------------	|--------------	|--------------	|	
| t.integer  	| list_id     	| null: false 	|       	
| t.date     	| due_date    	| null: false	|  	
| t.string   	| status      	| null: false  	| 	
| t.datetime 	| created_at  	| null: false   | 	       	
| t.datetime 	| updated_at  	| null: false   |   	       	
| t.index    	| ["list_id"] 	|       	|       	
   





           ____lists_____

|     t.string "title"          | null: false 	|
|-------------------------------|-------------	|
|     t.integer "board_id"    	| null: false 	|
|     t.string "status"       	| null: false 	|
|     t.date "due_date"       	| null: false 	|
|     t.datetime "created_at" 	| null: false 	|
|     t.datetime "updated_at" 	| null: false 	|





                    ____Teams____


| column name 	| data type 	|    details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| user_id     	| integer   	| not null              	|
| board_id    	| integer   	| not null              	|




                          _Users_

| id              	| integer  	| not null, primary key     	|
|-----------------	|----------	|---------------------------	|
| username        	| string   	| not null, indexed, unique 	|
| email           	| string   	| not null, indexed, unique 	|
| password_digest 	| string   	| not null                  	|
| session_token   	| string   	| not null, indexed, unique 	|
| created_at      	| datetime 	| not null                  	|
| updated_at      	| datetime 	| not null                  	|


                ___Comments____

|  data type 	|      name     	|                                     	|
|:----------:	|:-------------:	|:-----------------------------------:	|
| t.integer  	|  "author_id"  	|             null: false             	|
| t.integer  	|   "card_id"   	|             null: false             	|
|   t.text   	| "description" 	|             null: false             	|
|  t.index   	| ["author_id"] 	| name: "index_comments_on_author_id" 	|
|  t.index   	|  ["card_id"]  	|  name: "index_comments_on_card_id"  	|
|            	|               	|                                     	|
