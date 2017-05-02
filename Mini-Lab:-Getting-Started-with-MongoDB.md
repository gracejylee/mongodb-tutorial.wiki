## Installation and Setup
* Download and extract the [binary files](https://www.mongodb.com/download-center?_ga=1.93492637.1015259962.1492523819#community).
* Copy the extracted folder to the location from which MongoDB will run.
```
mkdir -p mongodb
cp -R -n mongodb-osx-x86_64-3.4.4/ mongodb
```
* In the terminal, access your shell's bash_profile file.
```
emacs -nw .bash_profile
```
* Add this line to the file, replacing \<mongodb-install-directory> with the path to the extracted MongoDB archive (If you have a Mac, you can get the path to the directory by dragging the MongoDB folder to the terminal):
```
export PATH=<mongodb-install-directory>/bin:$PATH
```
* Before you start MongoDB for the first time, create the directory to which the mongod process will write data. By default, the mongod process uses the /data/db directory.
```
sudo mkdir -p /data/db
``` 
* Set permissions for the data directory.
```
sudo chmod a+rwx /data/db
```
* To run MongoDB, run the mongod process.
```
mongod
```

## Create a Collection and Import Data
* In MongoDB, databases hold **collections** of **documents**. If you are familiar with relational databases, you can think of a collection as the equivalent of a table in a RDBMS. In this tutorial we will be working with the **restaurants** collection in the **test** database. Here's a sample JSON document from the restaurants collection, which will contain information pertaining to 25359 restaurants in New York City: 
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
* In order to import data, you must have a **mongod** instance running on your machine. (This step should have already been completed in the Installation and Setup section.)
* Retrieve the restaurants data from https://raw.githubusercontent.com/mongodb/docs-assets/primer-dataset/primer-dataset.json by right-clicking and saving to Downloads as **primer-dataset.json**. 
* In a new terminal window, run
```
mongoimport --db test --collection restaurants --drop --file ~/Downloads/primer-dataset.json
```
* The **mongoimport** connects to a **mongod** instance running on localhost on port number 27017. 
* Congrats, the restaurant data from the **primer-dataset.json** file has now been imported to the **restaurants** collection in the **test** database!   

## Find and Query Data with the **mongo** Shell
* Run **mongo** to open the mongo shell.
* You can call the **count()** method to return the number of documents in a collection. We'll use this to verify that the data was imported successfully. This should return 25359.
```javascript
db.restaurants.count()
```
* Use **findOne()** to see one document.
```javascript
db.restaurants.findOne()
```
* Let's query by a top level field (e.g. **"borough"**). The following operation finds documents whose **borough** field equals **"Manhattan"**:
```javascript
db.restaurants.find( { "borough": "Manhattan" } )  
```   

## Insert Data
* Let’s **insert** a new JSON document for a restaurant called Vella into the restaurants collection:
```javascript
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

## Delete Data
* Next, try **removing** all the documents that match a specified condition (e.g. all restaurants in the borough of Staten Island):
```javascript
db.restaurants.remove( { "borough": "Staten Island" } )
```   

## Update Data
* You can use the **update()** method to update documents of a collection. Its parameters are:
    1.   a _**filter document**_ to find the documents to update,
    2.   an _**update document**_ to specify what needs to be changed,
    3.   an _**options parameter**_ (optional)
* Let's try updating a top level field (e.g. **cuisine**). 
    * First, we need to specify which document to update - the document in which the **"name"** field is equal to **"Juni"**. 
    * Use the **$set** operator to update the **cuisine** field.
    * Use **$currentDate** operator to update the **lastModified** field with the current date.
```javascript
db.restaurants.update(
    { "name" : "Juni" },
    {
      $set: { "cuisine": "American (New)" },
      $currentDate: { "lastModified": true }
    }
)
```
* Note: By default, the **update()** method updates a single document. Use the **multi** option to update all documents that match the criteria (not covered in this tutorial).     

## Using the mapReduce() Method
* MongoDB provides a **mapReduce** database command for performing map reduce operations over a collection. In the mongo shell, the **db.collection.mapReduce()** method is a wrapper around the mapReduce command.
* Let's start with a basic operation that will tell us how many restaurants of each cuisine there are in the collection.
* First, define the map function (in the mongo shell):
```javascript
mapper = function () { emit(this.cuisine, 1); };
```
* Next, define the reduce function:
```javascript
reducer = function (cuisine, count) { return Array.sum(count); };
```
* Pass both functions into the mapReduce method, along with the document where you want the output to be stored.
```javascript
db.restaurants.mapReduce(mapper, reducer, { out : "example1_results" } );
```
* Show the results: Use the find() method to display the document storing the output.
```javascript
db.example1_results.find()
```
* Let's try another example. Our goal will be to find the number of Italian restaurants in each borough.
* Define the map function.
```javascript
mapper = function() { emit(this.borough, 1); };
```
* Define the reduce function.
```javascript
reduce = function(borough, count) { return Array.sum(count); };
```
* Pass the two functions into the mapReduce method. This time, we will also use the **query** argument in order to specify which documents (i.e. the documents in which the cuisine field is equal to "Italian") are inputted to the **map** function.
```javascript
db.posts.mapReduce( 
   mapper, 	
   reducer, {  
      query:{cuisine:"Italian"},  
      out:"example2_results" 
   }
)
```
* Take a look at the results.
```javascript
db.example2_results.find()
```
That's it! We hope this tutorial was helpful!