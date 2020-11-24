         
                           


  /static_pages Controller #root**

            SESSION (routes for signing in and out)
 POST     /api/session/new    Sign In  
                                                   
  DELETE  /api/session         Sign Out 


      POST     /api/session/new    Sign In  
                                                       
      DELETE  /api/session         Sign Out 
                                                             

                USERS (routes to create or delete account)
           GET    /api/users/new**

           DELETE /api/users/:id**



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



                       

           _ LISTS_ (routes for creating, editing or deleting a list on a board)

* *       _ POST   /api/lists_
* *                                                   
* *        _GET    /api/lists/:id
* *                                         
* *        _PATCH  /api/lists/:id/edit_
* *                                           
* *        _PUT    /api/lists/:id _
* *                                           
* *        _DELETE /api/lists/:id _
        





                           ___CARDS___ (routes for creating, editing or deleting a card on a list)

* * ___POST        /api/cards




  * * ___GET        /api/cards/:id


 


   * * ___PATCH    /api/cards/:id/edit****_**__





   * * ___PUT      /api/cards/:id****_**__





   * * ___DELETE   /api/cards/:id**_**__



                    
            