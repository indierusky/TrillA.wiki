    ** HTML  /static_pages Controller #root**

            *** SESSION **
    *  POST     /api/session/new    Sign In                                                         
*      DELETE  /api/session         Sign Out                                                              

           **    USERS **
           **GET    /api/users/new**
           **DELETE /api/users/:id**

  ** **           CARDS****

****POST     /api/boards/:board_id/lists/:list_id/cards                                  ****


****GET      /api/boards/:board_id/lists/:list_id/cards/new                              ****


****GET      /api/boards/:board_id/lists/:list_id/cards/:id/edit                           ****


****PATCH    /api/boards/:board_id/lists/:list_id/cards/:id                                                    ****


****PUT      /api/boards/:board_id/lists/:list_id/cards/:id                            ****


****DELETE   /api/boards/:board_id/lists/:list_id/cards/:id       **    **
                    


          api_board_lists POST   /api/boards/:board_id/lists(.:format)                                                    api/lists#create
       new_api_board_list GET    /api/boards/:board_id/lists/new(.:format)                                                api/lists#new
      edit_api_board_list GET    /api/boards/:board_id/lists/:id/edit(.:format)                                           api/lists#edit
           api_board_list PATCH  /api/boards/:board_id/lists/:id(.:format)                                                api/lists#update
                          PUT    /api/boards/:board_id/lists/:id(.:format)                                                api/lists#update
                          DELETE /api/boards/:board_id/lists/:id(.:format)                                                api/lists#destroy
               api_boards POST   /api/boards(.:format)                                                                    api/boards#create
            new_api_board GET    /api/boards/new(.:format)                                                                api/boards#new
           edit_api_board GET    /api/boards/:id/edit(.:format)                                                           api/boards#edit
                api_board PATCH  /api/boards/:id(.:format)                                                                api/boards#update
                          PUT    /api/boards/:id(.:format)                                                                api/boards#update
                          DELETE /api/boards/:id(.:format)                                                                api/boards#destroy
                    