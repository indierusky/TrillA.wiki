           _ Boards _
*     t.integer   "team_id",      null: false
*     t.string    "title",        null: false
*     t.text      "description",  null: false
*     t.date      "due_date",     null: false
*     t.datetime  "created_at",   null: false
*     t.datetime  "updated_at",   null: false





              _Cards _
*     t.integer "list_id",      null: false
*     t.integer "board_id",     null: false
*     t.date "due_date",        null: false
*     t.string "task",          null: false
*     t.string "status",        null: false
*     t.datetime "created_at",  null: false
*     t.datetime "updated_at",  null: false
*     t.index ["board_id"], name: "index_cards_on_board_id"
*     t.index ["list_id"], name: "index_cards_on_list_id"





              _lists_
*     t.string "title",        null: false
*     t.integer "board_id",    null: false
*     t.string "status",       null: false
*     t.date "due_date",       null: false
*     t.datetime "created_at", null: false
*     t.datetime "updated_at", null: false
*     t.index ["board_id"], name: "index_lists_on_board_id"




             _ teams_
*     t.string "name",         null: false
*     t.string "type",         null: false
*     t.datetime "created_at", null: false
*     t.datetime "updated_at", null: false




                _users_
*     t.string "email",           null: false
*     t.string "session_token",   null: false
*     t.string "password_digest", null: false
*     t.datetime "created_at",    null: false
*     t.datetime "updated_at",    null: false
*     t.index ["session_token"], name: "index_users_on_session_token"





