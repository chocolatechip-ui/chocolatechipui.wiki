## Build Apps With Views

If you are building an app, you got some kind of data that you want to show your users. ChocolateChip-UI's views are how you do that. Views let you define objects to represent how your data gets rendering in the browser.

### Anchor Your View to an Element

When creating a view, you usually want to display data. To do so you need an element to display the data in. That element might be a div, or a nav or a list or an h1 or any other element. It really depends on the kind of data you need to display. ChocolateChip-UI offers a wide variety of layouts and widgets to let you create the interface you need. You can learn about [layouts here](https://chocolatechip-ui.github.io/v4/docs/layouts/layouts-intro.html) and about [widgets here](https://chocolatechip-ui.github.io/v4/docs/widgets/widgets-intro.html).

So to create a view, you use the view factory: $.View(). This takes any number of arguments, depending on how you want your view to be. Since we're talking about the view's anchor element, let see how to add that to a view. We do so by creating a variable that we assign our view object to:
 
    var listView = $.View({
       element: '#itemList'
    });

The above code presumes that your app has an element with an id of `itemList`. 

### Templates, So Many Choices

There are so many ways you can implement a views template. You can put it inside the element inside a script tag or template tag, or you can just put it as the content of the element, or you could put it in a script or template tag else where in your document and get their content with `.text()` and assign it to your view. Or you can define your template directly in the view. Personally, I like defining the template in the view because then everything is in one place. No need to look around in your app for where the template is. It makes the view a more complete unit that way. When defining a template in a view, you can use normal string concatenation. If you want better formatting with carriage returns, you'll need to escape them with a back slash. Here's an example of a view with an inline template:

    var listView = $.View({
      element: '#itemList',
      template: "<li>\
         <h3>{= data }</h3>\
      </li>"
    });

If you know you target browser support ES6 template literals or you created your project to use ES6 with Babel and JSPM, then you can use template literals. They make your code more readable because you don't need back slashes, etc.:


    var listView = $.View({
      element: '#itemList',
      template: 
      <li>
         <h3>{= data }</h3>
      </li>`
    });

Notice that we've been using the generic term `data` in our templates. This works when the data is a simple term, such as a string or number. If you template needs to consume a complex object with properties, you can indicate those properties with dot notation. Let's assume we have an object like the following:

    var person = {
       name: 'Joe',
       job: 'Developer',
       age: 23
    };

With this structure we can access the object's properties in our template as follows:

    var listView = $.View({
      element: '#itemList',
      template: 
      <li>
         <h3>{= data.name }</h3>
         <h4>{= data.job }</h4>
      </li>`
    });

You can learn more about [templates here](https://chocolatechip-ui.github.io/v4/docs/templates/templates-intro.html).


###Variables for Clarity

So far we've been using the generic term `data` in our templates. We do not have to accept this limitation. Using the view's `variable` property, we can define a variable to represent the data with a more meaningful term. For example, we can use the variable `person` in our template from above:

    var listView = $.View({
      element: '#itemList',
      // Define a variable for the template:
      variable: 'person',
      template: 
      <li>
         <h3>{= person.name }</h3>
         <h4>{= person.job }</h4>
      </li>`
    });

###Getting Data into the View

There are a number of ways to get data into our views. The simplest way is to pass it directly to the view as an argument of the view's render method. For example, with our view and person object from above, we can pass the data to the view and render it to the browser like this:

    listView.render(person);

We can also use the view's `data` property to tell the view what data to use. The advantage of this is that we do not need to pass anything to the view's render function. We just call the render function. When we do, the view uses the data assigned to it's data property to render the template. We can define data directly on the data property, which is fine when the data is really simple:

    var listView = $.View({
      element: '#itemList',
      // Define a variable for the template:
      variable: 'person',
      // Define data for the view:
      data: {
        name: 'Joe',
        job: 'Developer',
        age: 23
      },
      template: 
      <li>
         <h3>{= person.name }</h3>
         <h4>{= person.job }</h4>
      </li>`
    });
    // Render the view with the assigned data:
    listView.render();

As I mentioned earlier, this approach is fine if the data you are using is very trivial. However, mostly this will not be the case. In stead you'll want to have your data defined elsewhere and then pass the variable to your view's data property. We'll take the above example and just pass the person object variable to it:

    var listView = $.View({
      element: '#itemList',
      variable: 'person',
      // Define data for the view:
      data: person,
      template: 
      <li>
         <h3>{= person.name }</h3>
         <h4>{= person.job }</h4>
      </li>`
    });
    // Render the view with the assigned data:
    listView.render();

With our data source assigned to the view, whenever that sources get's changed, we can just call the view's render method to update it. However, if we have view's that change with user interaction, this can get complicated. ChocolateChip-UI offers models as a means to accomplish true data binding. Read on learn how.

###Binding Your Views to Models

ChocolateChip-UI has a model factory for encapsulating your data in a model object. When you bind a view to a model, any changes to the model cause the view to render with the changes automatically. To turn our person object into a model we do the following:

   var personModel = $.Model(person);

As you can see, all we have to do is pass the data we want to turn into a model as the sole argument of `$.Model()`. Once we have a model, we can assign it to a view. To do so, we use the view's model property:

    // Raw data:
    var person = {
       name: 'Joe',
       job: 'Developer',
       age: 23
    };

    // Create a model:
    var personModel = $.Model(person);

    // Bind the view to the model:
    var listView = $.View({
      element: '#itemList',
      variable: 'person',
      model: personModel,
      template: 
      <li>
         <h3>{= person.name }</h3>
         <h4>{= person.job }</h4>
      </li>`
    });
    // Render the view with the assigned model:
    listView.render();

After the initial rendering, any further manipulation of the model's data will cause the view to render with those changes.

###Events

You can also register events on a view. You might want to have a views child elements react to user input. In our previous view we have a list. Let's see how to register and event on the list item's H3. We use the view's events property. This takes an array of event objects. And event object has three properties, the event, a delegated element and a callback to fire when the event occurs. If you want to register the event on the parent element, that is, the element on which the view is anchored, then leave the element out or use the term `self`. Otherwise, to use a child of the view, provide the element name.

    var listView = $.View({
      element: '#itemList',
      variable: 'person',
      model: personModel,
      template: 
      <li>
         <h3>{= person.name }</h3>
         <h4>{= person.job }</h4>
      </li>`,
      events: [
        {
           event: 'tap',
           element: 'h3',
           callback: function(e) {
             alert($(this).text());
           }
        }
      ]
    });

You can register as many events as you need, but don't go over board.

###Giving Your View Some Style

You can also define a style for your view. This is done using the view's style property. When you do so, ChocolateChip-UI creates a virtual stylesheet for the view. If your view is using default layouts or widgets, you probably won't need to define any styles on the view. However, if your view has a custom layout, defining the styles in the view itself makes it easier to port that view to other projects while maintain the look and feel.

ChocolateChip-UI uses a special object notation to define view styles. Your style definition is a JavaScript object. As such, selectors must be quoted. If properties are hyphenated, they must be quoted. But you can skill that if you camel case the property. Values need to be quoted.


    var listView = $.View({
      element: '#itemList',
      variable: 'person',
      model: personModel,
      template: 
      <li>
         <h3>{= person.name }</h3>
         <h4>{= person.job }</h4>
      </li>`,
      styles: {
         // Style the list itself:
         border: 'solid 1px #555',
         margin: '20px',
         // Style the list items:
         '> li *': {
            color: 'blue'
         }
      }
    });

To learn more about styling your views, please read [the documentation](https://chocolatechip-ui.github.io/v4/docs/views/views-styles.html).
