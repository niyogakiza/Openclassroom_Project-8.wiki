### model.js 
The model.js file manages the model and its functions that allow managing the CRUD
1. Create
2. Read
3. Update
4. Delete
of our tasks
*  This function creates a model instance to store database.
```
function Model(storage) {
		this.storage = storage;
	}
```
1. create: It creates a new item with a title and the possibility to have a callback.

2. read: This function is to find a model in the storage with two possible arguments, a query(an id) and a 
          callback. if no query is given this will find all the data of the storage.

  3-4. The first function allows you to update an item, the second to delete an item then the third one deletes 
       all items, so it updates an item by providing an id the data to update and a callback when completed and 
       saves it.
* getCount: This function allows us to get the todos count and perform a callback function with this count
```
	Model.prototype.getCount = function (callback) {
		var todos = {
			active: 0,
			completed: 0,
			total: 0
		};

		this.storage.findAll(function (data) {
			data.forEach(function (todo) {
				if (todo.completed) {
					todos.completed++;
				} else {
					todos.active++;
				}

				todos.total++;
			});
			callback(todos);
		});
	};
```
