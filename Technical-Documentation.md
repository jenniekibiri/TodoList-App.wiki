# Developer Guide

## Start the project
`npm install` to Install the required  dependencies

![](https://i.imgur.com/IRUrDiK.png)
## Language And Framework used

The app is implemented using vue-js which is a javascript framework for building interactive web interfaces.

##  Controller.js
 contains all the methods  to perform any task in the todo
 - The controller act as linker between model and view files

## Model.js 
creates an instance of the storage
 - Has functions to write data into the browsers local-storage and manipulate the data 



## View.js 
  - abstracts the DOM 
  - Takes a todo application event and registers the handler
  
## store.js
 - A "store" is basically a container that holds your application state. 

##  Helper.js
 - Has Helper functions which make complicated or repetitive tasks a bit easier, and keep your code DRY 
  ```javascript
      window.qsa = function (selector, scope) {
		return (scope || document).querySelectorAll(selector);
	}; 
```
 - The function selects all elements with the same the classname.

  ## template.js
  - let us bind data to the DOM.
  

 ## app.js
  - main entry of our app where all functions are called


## Test folder

 - contains the tests and spec runner file.

- `ControllerSpec.js` - all the tests goes in this file
 `SpecRunner.html` -  which is simply the HTML file that puts all your source and spec files together, runs them in a browser using that browser's JavaScript engine, and returns a page that shows you how many/which of your tests passed and failed

Once the project set up is done run the ``` index.html``` file with LiveServer to have something like this.

![](https://i.imgur.com/b8GPo8y.png)

##  Creating a new Todo
![](https://i.imgur.com/HIWoLy9.png)

 - To create a new todo item write in the white rectangle with "what needs to be done?" placeholder.
 - To add an item the addItem method is called which takes title as a parameter.
 - The add method checks if a user adds an empty to if and deletes it.
 - clears the todo item from the input once added to the list

```javascript
   controller.prototype.addItem = function (title) {
    var self = this;

    if (title.trim() === "") {
      return;
    }

    self.model.create(title, function () {
      self.view.render("clearNewTodo");
      self._filter(true);
    });
  };
```
  

## Editing a Todo
 - To edit a todo item simply double tap on the item and  tap ``enter`` or outside the todo list to save

 ![](https://i.imgur.com/IizL0M3.png)

```javascript
    Controller.prototype.editItem = function (id) {
    var self = this;
    self.model.read(id, function (data) {
      self.view.render("editItem", { id: id, title: data[0].title });
    });
  };
```
- takes id of the item reads from the localstorage the item with id and edits it.
- the edited item is the displayed using ``view.render()``
### other methods called when editing a todo
editItemSave() -updates the todo in the model
editItemCancel - cancels the item in edit mode.

## Removing Todo
- There is red cross on the right side of each todo which should remove the todo if you click on it.
![](https://i.imgur.com/Y6HWKRt.png).
```javascript
   Controller.prototype.removeItem = function (id) {
    var self = this;
    var items;
	console.log(items)
    self.model.read(function (data) {
      items = data;
	  console.log(data)
    });

    items.forEach(function (item) {
      if (item.id === id) {
        console.log("Element with ID: " + id + " has been removed.");
      }
    });

    self.model.remove(id, function () {
      self.view.render("removeItem", id);
    });

    self._filter();
  };
```
- takes a parameter id and remove the todo with given parameter id from both model and view


## Mark a Todo as complete.
- There is a circle to the left of each todo which if you toggle it will appear green to mark the item as complete and if you toggle again if will render an item as incomplete.

![](https://i.imgur.com/GEkGI1L.png)

```javascript
    Controller.prototype.toggleComplete = function (id, completed, silent) {
    var self = this;
    self.model.update(id, { completed: completed }, function () {
      self.view.render("elementComplete", {
        id: id,
        completed: completed,
      });
    });

    if (!silent) {
      self._filter();
    }
  };
```
- takes in the Id and complete status if the todo and also a boolean


## Filters
- To filter the list we have buttons and the bottom of the list which will filter the all items in the list based on category.
- filtering happens based on the active route 
```javascript
    Controller.prototype._filter = function (force) {
    var activeRoute =
      this._activeRoute.charAt(0).toUpperCase() + this._activeRoute.substr(1);

    // Update the elements on the page, which change with each completed todo
    this._updateCount();

    // If the last active route isn't "All", or we're switching routes, we
    // re-create the todo item elements, calling:
    //   this.show[All|Active|Completed]();
    if (
      force ||
      this._lastActiveRoute !== "All" ||
      this._lastActiveRoute !== activeRoute
    ) {
      this["show" + activeRoute]();
    }

    this._lastActiveRoute = activeRoute;
  };
```
## other method called
- updateFilterState
 - updates the page content based on the filter

1. ### All
- The all filter shows all the todo, complete and incomplete.
 
![](https://i.imgur.com/4Ho4iaH.png)
```javascript
    Controller.prototype.editItem = function (id) {
    var self = this;
    self.model.read(id, function (data) {
      self.view.render("editItem", { id: id, title: data[0].title });
    });
  };
```

2. ### Active
- Shows only the active todo (which dont have a line striked through them.

![](https://i.imgur.com/nRHrdpn.png)
```javascript
    Controller.prototype.showActive = function () {
    var self = this;
    self.model.read({ completed: false }, function (data) {
      self.view.render("showEntries", data);
    });
  };
```
- reads all the todos with status of complete false

2. ### Complete
- this filter will show the todo with a line striked thoough.

![](https://i.imgur.com/LiFGwXz.png)
```javascript
 Controller.prototype.showCompleted = function () {
    var self = this;
    self.model.read({ completed: true }, function (data) {
      self.view.render("showEntries", data);
    });
  };
```
- reads all the todos with status of complete true

3. ### Clear completed
- Removes all the complete todos.

![](https://i.imgur.com/rGz3c1j.png)
```javascript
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
- This method removes all the completed todos from the Dom and the storage
## Other Methods
Setview()
gives us the active route for the current page
```javascript
    Controller.prototype.setView = function (locationHash) {
    var route = locationHash.split("/")[1];
    var page = route || "";
    this._updateFilterState(page);
  };
```
## important to read the comments in the codebase.
## Ho to get started with the Tests
1. Read the suite - describe()
2. Read the spec it()
3. Write the expecations expect(yourvalue).tobe(actualvalue)

# [Tests](https://github.com/jenniekibiri/TodoList-App/wiki/Tests)
# [Audit reports](https://github.com/jenniekibiri/TodoList-App/wiki/Audit-Reports--Competitor-Site-vs-Our-Site)