### controller.js
This file called controller.js makes it possible to make the link between the model and the view, it passes the model and the view as arguments, then binds different events for which it will present in next code flow. Here is the code example:
```
function Controller(model, view) {
		var self = this;
		self.model = model;
		self.view = view;

		self.view.bind('newTodo', function (title) {
			self.addItem(title);
		});

		self.view.bind('itemEdit', function (item) {
			self.editItem(item.id);
		});

		self.view.bind('itemEditDone', function (item) {
			self.editItemSave(item.id, item.title);
		});

		self.view.bind('itemEditCancel', function (item) {
			self.editItemCancel(item.id);
		});

		self.view.bind('itemRemove', function (item) {
			self.removeItem(item.id);
		});

		self.view.bind('itemToggle', function (item) {
			self.toggleComplete(item.id, item.completed);
		});

		self.view.bind('removeCompleted', function () {
			self.removeCompletedItems();
		});

		self.view.bind('toggleAll', function (status) {
			self.toggleAll(status.completed);
		});
	}

```
### controller code breakdown
* The setView loads and initializes the view
* showAll:  display all the todos items
* showActive: displays only the active todos(the one that still not yet done)
* showCompleted: displays all completed items
* addItem: adds the item to the list
* editItem: it makes editing mode possible
* editItemSave: it saves edited item
* editItemCancel: cancel the item editing mode 
* removeItem: it removes the item and its id
* removeCompletedItems: removes all completed items from the DOM and storage
```
	Controller.prototype.removeCompletedItems = function () {
		var self = this;
		self.model.read({ completed: true }, function (data) {
			data.forEach(function (item) {
				self.removeItem(item.id);
			});
		});

		self._filter();
	};
```
* toggleComplete: it passes an id to know which to toggle as complete between complete and active
 then updates the completed ones
* toggleAll: it will take all todos and display them with there current status(means the active and completed ones)
* _updateCount: Updates the pieces of the page which change depending on the remaining number of todos.
* _filter : it filters todos based on the current route.
* _updateFilterState: it updates the current  filter navigation(all,active and completed)
```
Controller.prototype._updateFilterState = function (currentPage) {
		// Store a reference to the active route, allowing us to re-filter todo
		// items as they are marked complete or incomplete.
		this._activeRoute = currentPage;

		if (currentPage === '') {
			this._activeRoute = 'All';
		}

		this._filter();

		this.view.render('setFilter', currentPage);
	};
```