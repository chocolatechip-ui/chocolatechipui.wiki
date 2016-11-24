ChocolateChip-UI has models for storing data. Of course you can use plain JavaScript objects with your views. They'll render just fine. But models offer one feature that plain JavaScript models do not: data binding. You can use a view's `model` property to tell it to bind to a view. When you do this, whenever the model changes, the view gets rendered.

Creating a model is simple, you use the model factory method. Just pass in your data and assign it to a variable:

    var myModel = $.Model(myData);

You can then assign the model to a view:

    var myView = $.View({
      element: '#list',
      // Assign myModel to this view:
      model: myModel,
      template:
      "<li>\
        <h3>;{= data }</h3>
      </li>"
    });

Model Methods
-------------

Besides data binding, models offer some useful methods that plain JavaScript objects do not.

There are two kinds of models and the methods differ accordingly. When you pass a model an object, only object methods will work with it. When you pass the model an array, only the array-type methods will work with it.

Object Model Methods
--------------------

get(property)

This method gets the value of the provided property.

set(property, data)

This method set the value of the provided property and data.

merge(object)

This method lets you merge another object into the current model object. If the model object has identical properties as the object being merged, the model object's property values will be replaced by those of the merged object. If the merged object has properties that the model object does not have, those will be added to the model object.

mixin(object)

This method lets you mixin another object into the current model object. If the model object has identical properties as the object being mixed in, the model object's properties will remain unaffected by the properties of the object being mixed in. If the mixed in object has properties that the model object does not have, those will be added to the model object.

remove(property)

This method will remove the provided property from the model object.


Array Model Methods
-------------------

getPropAt(property, position)

This method lets you get the value of the property at the provided position in the model. For examples to get the value of the name property on the first object in the array, you would do the following:

    var name = myModel.getPropAt('name', 0);

To get the last item you can use `-1`, for the next to the last, `-2`.

setPropAt(property, value, position)

This method will set the provided property to the value at the position indicated. If the property already exists, its value will be updated. If it does not exist, it will be added. If the position does not match anything in the collection, ChocolateChip-UI will log an error alerting you to the problem.

If this operation is successful, it will trigger any bound views to render.

push(data)

This method will add the provided data to the end of the model collection. This works the same as the array method of the same name.

If this operation is successful, it will trigger any bound views to render.

pop()

This method will remove the last object from the model collection. You can capture it by assigning it to a variable. This works the same as the array method of the same name.

If this operation is successful, it will trigger any bound views to render.

unshift(data)

This method will add the provided data to the beginning of the model collection. This works the same as the array method of the same name.

If this operation is successful, it will trigger any bound views to render.

shift()

This method will remove the first object from the model collection. You can capture it by assigning it to a variable. This works the same as the array method of the same name.

If this operation is successful, it will trigger any bound views to render.

slice(start, end)

This method allows you to get a piece of the model's collection. The start must be with the range of existing items in the collection. By providing a negative number, the count will be from the end of the collection, so `-1` would be the last item. The end value is how far ahead you want to get items. An end value of `0` would return nothing. A value of 1 will return one items from the position, etc. This works the same as the array method of the same name.

Since this returns a copy of the collection's data, it does not trigger bound views to render.

splice(start, end, data)

This method allows you to insert data into the model's collection. This works exactly like the array equivalent. By providing an end value greater than `0`, any items in those positions will be replaced by the provided data. This works the same as the array method of the same name.

If this operation is successful, it will trigger any bound views to render.

insert(position, data)

This method is a simplifed way of inserting data into the model's collection. Unlike `splice`, it is not possible to replace items in the collection. Instead the data is inserted at the provided position, effectively lengthening the collection.

If this operation is successful, it will trigger any bound views to render.

pluck(property)

This method allows you to get an array of the values of the provided property. So, say your collection has an age property. By passing the age property you would get back an array of all ages in the collection:

    var ages = myModel.pluch('age');
    console.log(ages.length);

indexOf(element, startFrom)

This method works the same as the array method of the same name.

find(callback)

This method lets you do a search in a model. The callback is the predicate you use to do the search. This works the same as the array method of the same name.

findIndex(callback)

This method allows you to find the index of an object based on some criterion. This works the same as the array method of the same name.

forEach(callback)

This method lets you run a callback against all objects in the colleciton. This works the same as the array method of the same name.

filter(...args)

This method lets you filter out objects based on the provided criteria. This works the same as the array method of the same name.

map(...args)

This method lets you run a callback against all the objects in the collection.  This works the same as the array method of the same name.

reverse()

 This works the same as the array method of the same name.

If this operation is successful, it will trigger any bound views to render.

sort(compareFunction)

This method lets you sort the objects in the collection based on the provided criteria. This works the same as the array method of the same name.

orderBy(...props)
This method lets you order the objects in the collection based on the provided properties. The default sort order is ascending. Prefixing a property with a hyphen forces the sort for that property to be descending.

If this operation is successful, it will trigger any bound views to render.

concat(data)

This method lets you concat another array of object to the model. This works the same as the array method of the same name.

If this operation is successful, it will trigger any bound views to render.

unique()
This method lets you get rid of duplicate objects from the model's collection.

If this operation is successful, it will trigger any bound views to render.

eq(position)

This method lets you get an object based on its position in the collection. This is like using brackets with an index to get an item from an array.

size()

This method lets you get the number of items in the model's collection.


Shared Methods
--------------

Both object and array models share the following methods:



replace(object)

This method will replace the model object with the provided object. You would use this where the model object is complex and a mixin or merge or set would not give you the quick change you need.

If this operation is successful, it will trigger any bound views to render.

purge()

This will replace the model object with an empty object `{}`.

If this operation is successful, it will trigger any bound views to render.

on(event, callback)

This method allows you to attach events to a model. You might want to do this to validate data or any number of other scenarios. Since this is not the DOM, you can use any tern for the event, along with a callback to execute when the event is fired. You use the `trigger` method to fire an event (see below).

    myModel.on('post', function() {
      var data = myModel.get();
      // Post data to server...
    })
    // Then elsewhere:
    $('#post').on('tap', function() {
      myModel.trigger('post')
    })

trigger(event, data)

This method triggers and event register on the model. This only works for events registered on the same model, not on other models. If you pass data as the second argument, this gets passed to the event callback as its first parameter:

    myModel.on('announce', function(msg) {
      alert(msg);
    })
    // Then elsewhere:
    $('#announce').on('tap', function() {
      myModel.trigger('announce', 'This is the message.')
    })


off(event)

This method removes the provided event from the model.

stop()

This method stop a model from responding to triggered events. It differs from `off(event)` in that you can turn the model back on again later with the `start()` method (see below).

start()

If a model has been stopped from reacting to triggered events, you can turn it back on with this method.