## Installation and Setup
* Follow the instructions on [this page](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/ ) to install MongoDB on your Mac. Feel free to ask Grace or Muriel for help if you run into trouble!

## Create a Collection and Import Data
* In this tutorial, we will be working with the **restaurants** collection in the **test** database. Here's a sample JSON document in the restaurants collection: 
> {
>   "address": {
>     "building": "1007",
>     "coord": [ -73.856077, 40.848447 ],
>     "street": "Morris Park Ave",
>     "zipcode": "10462"
>  },
>  "borough": "Bronx",
>  "cuisine": "Bakery",
>  "grades": [
>     { "date": { "$date": 1393804800000 }, "grade": "A", "score": 2 },
>     { "date": { "$date": 1378857600000 }, "grade": "A", "score": 6 },
>     { "date": { "$date": 1358985600000 }, "grade": "A", "score": 10 },
>     { "date": { "$date": 1322006400000 }, "grade": "A", "score": 9 },
>     { "date": { "$date": 1299715200000 }, "grade": "B", "score": 14 }
>  ],
>  "name": "Morris Park Bake Shop",
>  "restaurant_id": "30075445"
>}