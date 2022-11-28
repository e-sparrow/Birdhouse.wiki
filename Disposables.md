# What is it

You should know about this system interface - **IDisposable**. It's used in a lot of cases you can face like a streams in serialization or other things for this interface was designed. 

It contain just one method: **Dispose();**

# What changed

Talk about why did I created this page - disposables usage in Birdhouse.

## Composites

Now, you can composite disposables to kill two, three or more birds in one stone (dispose multiple instances with one method invocation).

For this, use **CompositeDisposable** class or extension method **Combine** like that:
```csharp
...
// For example, you got 3 disposable objects you wanna composite:
var compositeDisposable = disposable1
    .Combine(disposable2)
    .Combine(disposable3);

compositeDisposable.Dispose();
```

## Disposables and lists

It's much more interesting - add objects to lists as disposables. It makes some registration or other stuff much more handy, because you can registrate some object with method, where service will do some operations with the object and add's it to his internal list. 

To realize that, use the extension methods:
```csharp
...
// Suppose you have object called 'subject' you wanna add to list and remove from that calling Dispose method:
var list = new List<object>();
vat disposable = subject.AddAsDisposableTo(list);

// Instead of using list.Remove(subject) now you can use disposable.Dispose() and you can return that value to remove this value from the list in the other context where you don't know about this list.
// Or, for example, you can combine this disposable with other ones

// You can look examples of this in *ConversionHelper* script or in extensions for that - here I use IDisposable to register conversions. I wanna try to add this feature everywhere in the project where it can be usable
```

_Note from 28.11.2022: sure, there is a possibility that the object will no longer be in the list. I planning to create more controllable collection that will allow to add elements with only this way (and withour possibility to clear)_