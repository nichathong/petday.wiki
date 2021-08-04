```javascript
{
    entities: {
        bussineses: {
            1: {
                business_id: 1,
                name: "Crepevine Restaurant",
                description: "Creperies, Breakfast & Brunch, American(new)",
                img_url: "https://s3-media0.fl.yelpcdn.com/bphoto/ilmy4rgOXuA48W9GPO8lew/o.jpg",
                address: "1310 Burlingame Ave, Burlingame, CA, 94010",
                category: "Restaurant",
                stars: 4,
                cost: "$$",
                phone_number: "(650) 344 - 1310",
                hours: "Mon 8:00 AM - 9:00 PM,
                        Tue 8:00 AM - 9:00 PM,
                        Wed 8:00 AM - 9:00 PM,
                        Thu 8:00 AM - 9:00 PM,
                        Fri 8:00 AM - 9:00 PM,
                        Sat 8:00 AM - 9:00 PM,
                        Sun 8:00 AM - 9:00 PM"
                }

            2: {
                business_id: 2,
                name: "Shin's Tofu House",
                description: "Korean, Barbeque",
                img_url: "https://www.yelp.com/biz_photos/shin-s-tofu-house-burlingame?select=y9BAizIE1FhPCYrRVQsOsQ",
                address: "1310 Old Bayshore Hwy Burlingame, CA, 94010",
                category: "Korean BBQ",
                stars: "4",
                cost: "$$"
                phone_number: "(650) 477 - 2748"
                hours: "Mon 4:00 AM - 9:00 PM,
                        Tue 4:00 AM - 9:00 PM,
                        Wed 4:00 AM - 9:00 PM,
                        Thu 4:00 AM - 9:00 PM,
                        Fri 4:00 AM - 9:00 PM,
                        Sat 4:00 AM - 9:00 PM,
                        Sun Closed"
            },
        },
        reviews: {
            10: {
                id: 10,
                body: "This place is awesome. Staffs are super friendly and delicious food"
                rating: 5,
                business_id: 1,
                reviewer_name: "Mary T.",
                reveiewer_img_url: "https://s3-media0.fl.yelpcdn.com/bphoto/5xTJ0tEbKNW7_IvO3vascQ/o.jpg",
                review_phots: "spaghetti meatballs!"

            }

            12: {
                id: 12,
                body: "Super delicious! we loved it!!!"
                rating: 5,
                business_id: 2,
                reviewer_name: "Akanov",
                reveiewer_img_url: "https://www.yelp.com/biz/shin-s-tofu-house-burlingame?osq=Dog+Friendly+Restaurants",
                review_phots: "fishes are so fresh"
            },
        },

        ui: {
            loading: true/false,
        },

        session: {
            currentUser: null,
        },

        errors: {
            session: ["Invalid credentails",
        },
    }
}

