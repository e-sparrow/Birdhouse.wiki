### Idea 1: Custom routine system
That would be designed to replace obsolete unity native coroutines with possibility make it as convenient as possible for already working projects.

Features:
1. Legacy coroutines support
2. Synchronization support
3. YieldInstruction and Task yield support
4. Start routine from everywhere possibility
5. Routine groups to stop all the routines in the group
6. Routine management editor window
7. Possibility to catch exceptions in the routines
8. Fluent interface (for routines and native enumerators used to simple coroutines and new routines)
9. A lot of additional yield instructions

Maybe:
1. Routine duration prediction
2. Routine running progress prediction
3. Routine instructions displaying in the editor window
4. Routines can return value

Nominal examples:
```csharp
// Case of 1 point
StartCoroutine(ExampleCoroutine()); // Old coroutines
// Case of 4 point
var routine = Routines.Start(ExampleCoroutine()); // New routines

...

// Case of 2 point
var routine = Routines.Start(ExampleCoroutineWithResult());
var result = routine.Sync(); // It could be used to synchonize main thread to use short routines 

...

// Case of 5 point
var group = Routines.GetOrCreateGroup("Group 1");
var routine = group.Start(ExampleCoroutine());
// Case of 7 point
routine.Handle(Handle);

void Handle(Exception exception) => throw exception;

...

// Case of 8 point
Routines
    .GetOrCreateGroup("Group 1")
    .Start(ExampleCoroutine()
    .ContinueWith(NextExampleCoroutine())
    .Repeat(10))
    .Sync();

...

// Case of 3 point
IEnumerator ExampleRoutine()
{
    yield return new WaitForTask(Task.Delay(1000));
    yield return new WaitForSeconds(1f);
    
    // Case of 9 point
    yield return new WaitForTimeSpan(TimeSpan.FromSeconds(1));

    var dateTime = DateTime.Now + TimeSpan.FromMinutes(1);
    yield return new WaitForDateTime(dateTime);
}
```

### Idea 2: Loadables
It's would be designed to preload objects. In particular that applies to Addressables and Bundles.