```js
{ 
 entities: {
          users: { 
               1: {
                id: 1,   
                email: "albert@gmail.com", 
                username: "albertp", 
                authoredNotesIds: [1,3,4,6,7], 
                  }
               }
           notes: {
                2: {
                 id: 2, 
                 body: "Check the mail", 
                 authorId: 1,
                 reminder: true, 
                 label: false
                    }
                 }
}