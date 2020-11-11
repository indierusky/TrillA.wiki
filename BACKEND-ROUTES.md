          this page is currently under construction   (lol! throwback) please bear with me as 
                        I have a lot of studying to do. My apologies but this text editor is so 
                        frustrating and I have a test to prepare for.  I will have this sparkling next week.
                        please bear with me.  The content I spent a good amount of time on.  The presentation is 
                        difficult with this text editor.   I will figure it out later.  

                           
***
Next week it will be done!


 ** HTML  /static_pages Controller #root**

            *** SESSION **. (routes for signing in and out)
    *  POST     /api/session/new    Sign In  
                                                       
*      DELETE  /api/session         Sign Out 
                                                             

                **USERS **. (routes to create or delete account)
           **GET    /api/users/new**

           **DELETE /api/users/:id**


                              ___CARDS___ (routes for creating, editing or deleting a card on a list)

* * ___POST        /api/boards/:board_id/lists/:list_id/cards****_**__



* * ___GET        /api/boards/:board_id/lists/:list_id/cards/new****_**__
 


* * ___PATCH    /api/boards/:board_id/lists/:list_id/cards/:id/edit****_**__



* * ___PUT      /api/boards/:board_id/lists/:list_id/cards/:id****_**__



* * ___DELETE   /api/boards/:board_id/lists/:list_id/cards/:id**_**__

                    
                                   

                      _ LISTS_ (routes for creating, editing or deleting a list on a board)

* *       _ POST   /api/boards/:board_id/lists_
* *                                                   
* *        _GET    /api/boards/:board_id/lists/new_
* *                                         
* *        _PATCH  /api/boards/:board_id/lists/:id/edit_
* *                                           
* *        _PUT    /api/boards/:board_id/lists/:id _
* *                                           
* *        _DELETE /api/boards/:board_id/lists/:id _
        


                   _BOARDS_   (routes for creating, editing or deleting a board)                
* *         _**POST   /api/boards **_
* *                                                                  
* *         _**GET    /api/boards/new**_
* *                                                      
* *         _**GET    /api/boards/:id/edit**_
* *                                                           
* *         _**PATCH  /api/boards/:id**_

* *        _**PUT    /api/boards/:id**_
* *                                                                 
* *        _**DELETE /api/boards/:id**_
* *                     

