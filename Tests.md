## tests
#62 -checks if view and model are displayed
```javascript
describe("controller", function () {it("should show entries on start-up", function () {
...
    // TODO: write test
    var todo = [
      {
        title: "My first entry",
        completed: false,
      },
      {
        title: "my second entry",
        completed: true,
      },
    ];
    setUpModel([todo]);
    subject.setView("");
    expect(view.render).toHaveBeenCalledWith("showEntries", [todo]);
    expect(todo).toBeDefined();
  });
```
 #86 - Tests only active are displayed
```javascript
describe("routing", function () {
...

 it("should show active entries", function () {
      // TODO: write test
      var todo = [
        {
          title: "My first entry",
          completed: false,
        },
        {
          title: "my second entry",
          completed: true,
        },
      ];
      setUpModel([todo]);
      subject.setView("#/active");

      expect(model.read).toHaveBeenCalledWith(
        {
          completed: false,
        },
        jasmine.any(Function)
      );
    });
```
 #90 -tests that only completed items are displayed
```javascript
it("should show completed entries", function () {
      // TODO: write test
      var todo = [
        {
          title: "My first entry",
          completed: false,
        },
        {
          title: "my second entry",
          completed: true,
        },
      ];
      setUpModel([todo]);
      subject.setView("#/completed");
      expect(model.read).toHaveBeenCalledWith(
        {
          completed: true,
        },
        jasmine.any(Function)
      );
    });
```
 #137 - tests  that all items are displayed both complete and incomplete
```javascript
it('should highlight "All" filter by default', function () {
    // TODO: write test
    var todo = [
      {
        id: 0,
        title: "TodoNumber1",
        completed: true,
      },
      {
        id: 1,
        title: "TodoNumber2",
        completed: false,
      },
    ];

    setUpModel(todo);

    subject.setView("/");

    expect(view.render).toHaveBeenCalledWith("setFilter", "");
  
  });
```
 #141 - tests the filter "active" only incomplete todos should be displayed
```javascript 
it('should highlight "Active" filter when switching to active view', function () {
    // TODO: write test
    var todo = [
      {
        id: 0,
        title: "TodoNumber1",
        completed: true,
      },
      {
        id: 1,
        title: "TodoNumber2",
        completed: false,
      },
    ];
    setUpModel(todo);

    subject.setView("#/active");

    expect(view.render).toHaveBeenCalledWith("setFilter", "active");
     expect(model.read).toHaveBeenCalledWith(
        {
          completed:false,
        },
        jasmine.any(Function)
      );
  });
```
 #146 -tests that the filter "complete" should display only the completed todos
```javascript 
 describe("toggle all", function () {
    it("should toggle all todos to completed", function () {
      // TODO: write test
      var todo = [
        {
          id: 0,
          title: "TodoNumber1",
          completed: true,
        },
        {
          id: 1,
          title: "TodoNumber2",
          completed: false,
        },
      ];
      setUpModel(todo);

      subject.setView("#/completed");
      expect(view.render).toHaveBeenCalledWith("setFilter", "completed");
       expect(model.read).toHaveBeenCalledWith(
        {
          completed:true,
        },
        jasmine.any(Function)
      );
      
    });
```
 #150 -tests the check button if clicked it should update the view.
```javascript
 describe("toggle all", function () {
...
 it("should update the view", function () {
      // TODO: write test

      var todo = [
        {
          id: 0,
          title: "TodoNumber1",
          completed: true,
        },
      
      ];
      setUpModel(todo);
      subject.setView("");
      view.trigger("toggleAll", {
        completed: false,
      
      });
      expect(view.render).toHaveBeenCalledWith("elementComplete", {
        id: 0,
        completed: false,
      });
    });
  });

```
 #156 - tests if a todo is being created and displayed
```javascript

  describe("new todo", function () {
    it("should add a new todo to the model", function () {
      var todo = { id: 21, title: "my todo", completed: false };
      // TODO: write test
      setUpModel([todo]);
      subject.setView("");
      
      view.trigger("newTodo", "my todo");
      expect(model.create).toHaveBeenCalledWith(
        "my todo",
        jasmine.any(Function)
      );
    });
```
 #196 - test if a  todo is removed from the model
```javascript

  describe("element removal", function () {
    it("should remove an entry from the model", function () {
      // TODO: write test
      var todo = { id: 2, title: "the item to be removed", complete: true };
      setUpModel([todo]);
      subject.setView("");
      view.trigger("itemRemove", {
        id: 2,
      });
      expect(model.remove).toHaveBeenCalledWith(2, jasmine.any(Function));
    });
```