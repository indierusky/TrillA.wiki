   {

    Entities:

 {
      
 
Cards: 
{
     
       1: {
       
        id: 1,
        task: "Make MVP List",
        due_date: 11/09/20
        status: done,
        list_id: 1,
        board_id: 1,
        
      },

      2: {
       id: 2,
       task: "Create initial design Scheme",
       due_date: 11/16/20
       status: doing,
       list_id: 1,
       board_id: 1,
        
      },
       3: {
        id: 3,
        task: "Revise Resume",
        due_date: 11/16/20
        status: Scheduled,
        list_id: 2,
        board_id: 2,
        
      },
      4: {
        id: 4,
        task: "Apply for jobs",
        due_date: 11/24/20
        status: Scheduled,
        list_id: 2,
        board_id: 2,
        
      },

      5: {
       id: 5,
       task: "Invite my advisor Valerie Whitehouse to join project for advisement",
       due_date: 11/21/20
       status: Scheduled,
       list_id: 1,
       board_id: 1,
        
       },
       
       6: {
       id: 6,
       task: "Make Changes Valerie suggest",
       due_date: 11/22/20
       status: Scheduled,
       list_id: 1,
       board_id: 1,
        
       },
Lists: 
{

      1: {
        id: 1,
        task: "Create Rough Draft of Full Stack Project",
        due_date: 11/09/20
        status: doing,
        board_id: 1,
        
      },
      2: {
       id: 2,
       task: "Start Job Search Process",
       due_date: 11/24/20
       status: scheduled,
       board_id: 2,
        
      },

     Boards: {

      1: {
        id: 1,
        title: "Submit complete Full Stack Project",
        description: "Finish full stack project so that you can impress employers and complete app academy curriculum."
        due_date: 11/26/20
        status: doing,
        team_id: 2,
        
      },
      2: {
       id: 2,
       title: "Obtain a Job",
       description:"use the skills app academy has taught me and my previous education and work experience to obtain a job" 
       due_date: 5/01/21
       status: scheduled,
       team_id: 2,
        
      },
      
      
    Users: {

      1: {
        id: 1,
        email: "indierusky@gmail.com",
        password_digest: "aajklfdaj;lk" 
        session_token: "jdfkajljdddfa"      
      },
      2: {
        id: 2,
        email: "aaronjrobinson@hotmail.com",
        password_digest: "fakjfklaaf" 
        session_token: "eiurouro"    
      }
    },
  },



Teams: {

      1: {
        id: 1,
        name: "Dream Team",
        type: "Business" 
             
      },

      2: {
        id: 2,
        name: "App academy students",
        type: "Educational"     
      }
    },
  },


ui: 
   {

       loading: true/false,
       modal: true/false

    },


  errors:
 {
    login: ["Incorrect username and or Password"],
    Cards: ["Due date cannot be in the past"],
  },

  session: { currentUserId: 2 }

}