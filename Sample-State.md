{
    entities: {
        users: { // The current user can only see their own profile and not other users'.
            1: {
                id: 1,
                email: "peter@domain.com",
                firstName: "Peter",
                lastName: "Parker",
                restaurantIds: [2, 3], //list of restaurants owned by the user
                reviews: [1, 2],
                reservations: [5, 9]

            },
        },
        restaurants: {
            4: {
                id: 4,
                ownerId: 1,
                name: "Altra Paradiso",
                menu: "Candele Cacio e Pepe, Finocchio",
                address: "234 Spring St, New York, NY 10013",
                createdAt: "2023-02-24T15:11:40.430Z"
            },
            10: {
                id: 10,
                ownerId: 2,
                name: "M Grill",
                menu: "AYCE",
                address: "3832 Wilshire Blvd Suite 202, Los Angeles, CA 90010",
                createdAt: "2023-02-25T10:05:24.520Z"
            },
        },
        reviews: {
            2: {
                id: 2,
                body: "Was a special evening. Very impressed!",
                rating: 5,
                authorId: 1,
                restaurantId: 4,
                createdAt: "2023-02-25T10:05:24.520Z"
            },
        },
        reservations: {
            7: {
                id: 7,
                userId: 19,
                restaurantId: 20,
                partySize: 4,
                date: 2023/03/15,
                time: 18:00
            },
        },
    session: {
        currentUserId: 3,
    },
    errors: {
        login: ["Please fill out the required information"],
        reviewSubmit: ["Please fill in all fields"],
        rsvpSubmit: ["Please fill in all fields"]
    }
}