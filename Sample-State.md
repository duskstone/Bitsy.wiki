    {    
       entities: {    
          users: {     
            66: {   
                id: 66,    
                username:"rockmanexe20xx",    
                email:"rollfanlessthan3@email.com",
                firstName: "Jimmy Statllion",
                review_id: [9],
                shop_id: [56],
              }, 
            74: {
                id: 74,    
                username:"16bitgamer",    
                email:"8bitgamer@email.com",
                firstName: "Ben Steele",
                review_id: [54],
                shop_id: [33],
              }
             },
           products: {     
            12: {   
                id: 12,    
                name:"PokedexSketchbook",    
                description: "Hand-made leather bound sketchbook with your favorite
                original 151 pokemon",
                price: "30.00",
                shopId: 45
              }, 
            67: {
              id: 67,    
                name:"Crocheted Smough Keychain",    
                description: "Hand crocheted Smough Keychain",
                price: "15.00",
                shopId: 34
              },
            89: {
              id: 89,    
                name:"Eeveelution pixel sticker collection",    
                description: "Original eeveelution sticker designs",
                price: "5.00",
                shopId: 28
              }
             },
           reviews: {     
            54: {   
                id: 54,    
                body:"Arrived in perfect condition and better quality in person than the picture,
                perfect bday gift for my brother",    
                rating: 5,
                authorId: 17,
                productId: 44
              }, 
            9: {   
                id: 9,    
                body:"Best hand-made book I have ever bought from this site,
                its going to look great in my artbook collection",    
                rating: 5,
                authorId: 13,
                productId: 77
              },
           shop: {     
            56: {   
                id: 56,    
                name:"Rock n Roll",    
                numOfSales: 104,
                userId: 66,
              },     
            33: {   
                id: 33,    
                name:"4bitShop",    
                numOfSales: 112,
                userId: 74,
              }
             }
            },
            ui: {
               loading: true/false
            },
            errors: {
              login: ["Incorret username/password combination"],
              shopForm: ["Shop name cannot be blank"],
              reviewForm: ["Review body cannot be blank"],
            },
            session: {currentUserId: 25}

    }
 