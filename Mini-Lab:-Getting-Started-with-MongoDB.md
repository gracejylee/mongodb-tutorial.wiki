# Installation and Setup
* Follow the instructions on [this page](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/ ) to install MongoDB on your Mac. Feel free to ask Grace or Muriel for help if you run into trouble!  




# Create a Collection and Import Data
* In MongoDB, databases hold **collections** of **documents**. If you are familiar with relational databases, you can think of a collection as the equivalent of a table in a RDBMS. In this tutorial we will be working with the **restaurants** collection in the **test** database. Here's a sample JSON document from the restaurants collection: 
```json
{
  "address": {
     "building": "1007",
     "coord": [ -73.856077, 40.848447 ],
     "street": "Morris Park Ave",
     "zipcode": "10462"
  },
  "borough": "Bronx",
  "cuisine": "Bakery",
  "grades": [
     { "date": { "$date": 1393804800000 }, "grade": "A", "score": 2 },
     { "date": { "$date": 1378857600000 }, "grade": "A", "score": 6 },
     { "date": { "$date": 1358985600000 }, "grade": "A", "score": 10 },
     { "date": { "$date": 1322006400000 }, "grade": "A", "score": 9 },
     { "date": { "$date": 1299715200000 }, "grade": "B", "score": 14 }
  ],
  "name": "Morris Park Bake Shop",
  "restaurant_id": "30075445"
}
```
* You must have a running **mongod** instance in order to import data into the database. (This step should have already been completed in the Setup section.)
* First, retrieve the restaurants data from https://raw.githubusercontent.com/mongodb/docs-assets/primer-dataset/primer-dataset.json by right-clicking and saving to Downloads as **primer-dataset.json**.
* In a new terminal window, run
```
mongoimport --db test --collection restaurants --drop --file ~/Downloads/primer-dataset.json
```
* The **mongoimport** connects to a **mongod** instance running on localhost on port number 27017. 
* Congrats, the restaurant data from the **primer-dataset.json** file has now been imported to the **restaurants collection** in the **test database**!   




# Find and Query Data with the **mongo** Shell
* Run **mongo** to open the mongo shell.
* You can call the **count()** method to return the number of documents in a collection. We'll use this to verify that the data was imported successfully. This should return 25359.
``` 
> **db.restaurants.count()**
25362
```
* Use **findOne()** to see one document.
```
> **db.restaurants.findOne()**
{
	"_id" : ObjectId("59068448ac29b6c4113e7fec"),
	"address" : {
		"building" : "1007",
		"coord" : [
			-73.856077,
			40.848447
		],
		"street" : "Morris Park Ave",
		"zipcode" : "10462"
	},
	"borough" : "Bronx",
	"cuisine" : "Bakery",
	"grades" : [
		{
			"date" : ISODate("2014-03-03T00:00:00Z"),
			"grade" : "A",
			"score" : 2
		},
		{
			"date" : ISODate("2013-09-11T00:00:00Z"),
			"grade" : "A",
			"score" : 6
		},
		{
			"date" : ISODate("2013-01-24T00:00:00Z"),
			"grade" : "A",
			"score" : 10
		},
		{
			"date" : ISODate("2011-11-23T00:00:00Z"),
			"grade" : "A",
			"score" : 9
		},
		{
			"date" : ISODate("2011-03-10T00:00:00Z"),
			"grade" : "B",
			"score" : 14
		}
	],
	"name" : "Morris Park Bake Shop",
	"restaurant_id" : "30075445"
}
```
* Let's query by a top level field (e.g. **"borough"**). The following operation finds documents whose **borough** field equals **"Manhattan"**:
```
db.restaurants.find( { "borough": "Manhattan" } )  
```   




# Insert Data
* Let’s **insert** a new JSON document for a restaurant called Vella into the restaurants collection:
```
db.restaurants.insert(
   {
      "address" : {
         "street" : "2 Avenue",
         "zipcode" : "10075",
         "building" : "1480",
         "coord" : [ -73.9557413, 40.7720266 ]
      },
      "borough" : "Manhattan",
      "cuisine" : "Italian",
      "grades" : [
         {
            "date" : ISODate("2014-10-01T00:00:00Z"),
            "grade" : "A",
            "score" : 11
         },
         {
            "date" : ISODate("2014-01-16T00:00:00Z"),
            "grade" : "B",
            "score" : 17
         }
      ],
      "name" : "Vella",
      "restaurant_id" : "41704620"
   }
)
```  



# Delete Data
* Next, try **removing** all the documents that match a specified condition (e.g. all restaurants in the borough of Staten Island):
```
db.restaurants.remove( { "borough": "Staten Island" } )
```   


# Update Data
* You can use the **update()** method to update documents of a collection. The method accepts as its parameters:
    1.   a _**filter document**_ to find the documents to update,
    2.   an _**update document**_ to specify what needs to be changed,
    3.   an _**options parameter**_ (optional)
* Let's update a top level field (e.g. **cuisine**). 
    * First, we need to specify which document to update - the document in which the **"name"** field is equal to **"Juni"**. 
    * Use the **$set** operator to update the **cuisine** field.
    * Use **$currentDate** operator to update the **lastModified** field with the current date.
```
db.restaurants.update(
    { "name" : "Juni" },
    {
      $set: { "cuisine": "American (New)" },
      $currentDate: { "lastModified": true }
    }
)
```
* Note: By default, the **update()** method updates a single document. Use the **multi** option to update all documents that match the criteria (not covered in this tutorial).     




# Using the mapReduce() Method
* MongoDB provides a **mapReduce** database command for performing map reduce operations over a collection. In the mongo shell, the **db.collection.mapReduce()** method is a wrapper around the mapReduce command.
* Let's start with a basic operation that will tell us how many restaurants of each cuisine there are in the collection.
* First, define the mapper function (in the mongo shell):
```
mapper = function () { emit(this.cuisine, 1); };
```
* Next, define the reducer function:
```
reducer = function (cuisine, count) { return Array.sum(count); };
```
* Pass both functions into the mapReduce method, along with the filename where you want the output to be stored.
```
db.restaurants.mapReduce(mapper, reducer, { out : "example1_results" } );
```
* Show the results.
```
db.example1_results.find()
```
