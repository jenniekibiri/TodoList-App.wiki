# Developer Guide

## Start the project
`npm install` to Install the required  dependencies
Folder Structure

Folder Structure
├── ```
├── Js 
│   ├── app.js
│   ├── controller.js
│   ├── Helpers.js 
│   ├── model.js
│   ├── store.js
│   ├── template.js
│   └── view.js
├── Test
│   ├── ControllerSpec.js
│   └── SpecRunner.html
├── Index.
Once the project set up is done run the ``` index.html``` file with LiveServer to have something like this.

![](https://i.imgur.com/b8GPo8y.png)

##  Creating a new Todo
  - To create a new todo item write in the white rectangle with "what needs to be done?" placeholder.

`  
  Controller.prototype.addItem = function (title) {
    var self = this;

    if (title.trim() === "") {
      return;
    }

    self.model.create(title, function () {
      self.view.render("clearNewTodo");
      self._filter(true);
    });
  };
`
  ![](https://i.imgur.com/HIWoLy9.png)

## Editing a Todo
 - To edit a todo item simply double tap on the item and  tap ``enter`` or outside the todo list to save

 ![](https://i.imgur.com/IizL0M3.png)

## Removing Todo
- There is red cross on the right side of each todo which should remove the todo if you click on it.

![](https://i.imgur.com/Y6HWKRt.png).

## Mark a Todo as complete.
- There is a circle to the left of each todo which if you toggle it will appear green to mark the item as complete and if you toggle again if will render an item as incomplete.

![](https://i.imgur.com/GEkGI1L.png)

## Filters
- To filter the list we have buttons and the bottom of the list which will filter the all items in the list based on category.

1. ### All
- The all filter shows all the todo, complete and incomplete.

![](https://i.imgur.com/4Ho4iaH.png)

2. ### Active
- Shows only the active todo (which dont have a line striked through them.

![](https://i.imgur.com/nRHrdpn.png)

2. ### Complete
- this filter will show the todo with a line striked thoough.

![](https://i.imgur.com/LiFGwXz.png)

3. ### Clear completed
- Removes all the complete todos.

![](https://i.imgur.com/rGz3c1j.png)


# [Audit reports](https://github.com/jenniekibiri/TodoList-App/wiki/Audit-Reports--Competitor-Site-vs-Our-Site)