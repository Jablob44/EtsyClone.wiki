**Will update soon**. 

```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "theworkingetsy"
                email: "theworkingetsy@gmail.com"
            },
            2: {
                id: 2,
                username: "etsy2"
                email: "etsy2@gmail.com"
            }
        },

        products: {
            10: {
                id: 10,
                title: "something",
                body: "Something you can buy",
                price: 10,
                authorId: 1
            },
            11: {
                id: 11,
                title: "something else",
                body: "Something else you can buy",
                price: 15,
                authorId: 2
            }
        },

        reviews: {
            22: {
                id: 22,
                title: "best something",
                body: "this is the best something",
                rating: 5,
                authorId: 2,
                listingId: 10
            }
        },

        cartItems: {
            40: {
                id: 40,
                quantity: 10,
                userId: 2,
                listingId: 1
            }
        },

        session: {
            currentUser: {
                id: 2
            }
        }
    }
}
```
