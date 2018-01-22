### store.js
 This file manages our database and the functions that go with it, we define the store with a name and the 
 possibility of having a callback, it creates a database and new todos list if it doesn't already exist
* Two functions to search for one or all elements are available, in a case is one element it takes it as an object 
   and callback, when has completed the running, in another case, will retrieve all data from the collection and 
   take a callback. here is the code:
```
Store.prototype.find = function (query, callback) {
		if (!callback) {
			return;
		}

		var todos = JSON.parse(localStorage[this._dbName]).todos;

		callback.call(this, todos.filter(function (todo) {
			for (var q in query) {
				if (query[q] !== todo[q]) {
					return false;
				}
			}
			return true;
		}));
	};
```
```
Store.prototype.findAll = function (callback) {
		callback = callback || function () {};
		callback.call(this, JSON.parse(localStorage[this._dbName]).todos);
	};
```
* Then we have function to save or update the data of in item in our database.
* Function remove will delete an item from the database with its id
* The last drop function will delete all data and start from scratch, drop is used in database as delete.
```
Store.prototype.drop = function (callback) {
		var data = {todos: []};
		localStorage[this._dbName] = JSON.stringify(data);
		callback.call(this, data.todos);
	};
```