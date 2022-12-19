``` 
{
    entities: {
        users: {
            1: {id: 1,
            firstName: "Maxwell",
            lastName: "Fong",
            email: "mfong415@gmail.com",
            phoneNumber: 1002003000
            },
            2: {
                id: 2,
                firstName: "Nishant",
                lastName: "Racherla",
                email: "theGodNishant@gmail.com",
                phoneNumber: 1002003001
            }
        },
        restaurants: {
            1: {
                id: 1,
                name: "Marugame Udon",
                address: "3251 20th Ave, San Francisco, CA 94132",
                description: "",
                rating: 5.0,
                hours: "10:00AM - 9:00 PM"
            },
            2: {
                id: 2,
                name: "Pho Ha Tien",
                address: "1900 Ocean Ave, San Francisco, CA 94127",
                description: "",
                rating: 4.5,
                pricingRating: 1,
                hours: "10:00AM - 8:00 PM"
            }
        },
        menus: {
            1: {
                id: 1,
                restaurantName: "Marugame Udon",
                restaurantId: 1
            },
            2: {
                id: 2,
                restaurantName: "Pho Ha Tien",
                restaurantId: 2
            }
        },
        menuItems: {
            1: {
                id: 1,
                itemName: "Chicken pho",
                itemPrice: 12.95,
                description: "",
                menuId: 2
            },
            2: {
                id: 2,
                itemName: "Spring Rolls",
                itemPrice: 4.45,
                description: "",
                menuId: 2
            }
        },
        transactions: {
            1: {
                id: 1,
                userId: 1,
                total: 4.45
            }
        },
        transactionItems: {
            1: {
                id: 1,
                transactionId: 1,
                menuItemId: 2,
                quantity: 1,
                itemPrice: 4.45,
                total: 4.45
            }
        },
        reviews: {
            1: {
                id: 1,
                userId: 1,
                restaurantId: 2,
                description: "I love their chicken pho, its good for the soul!",
                rating: 5
            }
        }
    },
    ui: {
       loading: true/false,
       modal: true/false
    },
    errors: {
       login: ["Incorrect username/password combination"],
    },
    session: { currentUserId: 1 }
} 
```