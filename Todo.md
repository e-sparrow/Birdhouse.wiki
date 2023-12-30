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
10. Directives system (like console solutions work)
11. Serializable directive executions (remember invoked directives and their's order to execute them on start)
12. String processors (for example tag system for linguistic solutions)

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

***

### Idea 2: Loadables
It's would to be designed to preload objects. In particular that applies to Addressables and Bundles.

***

### Idea 3: Presets for serializable classes
It's would to be usable when user writes some custom classes, values of that he wants to save and use in other classes. 

In this case, user can replace the serializable class to scriptable object with same fields to just make few variations of that class and use it. But it's clamsy variant, because in this case user is forced to add new files to the assets hierarchy. 

What he would do if this class is so big and varied? 

What he would do if user has many similar classes?

In this cases serializable presets should help to the user. 
In my mind, in code implementation of this tool is so simple, like that:
```csharp
[SerializablePreset]
[SerializeField]
private CustomClass value;
```

Moreover, you can use it for standard classes and structures like ```string```s, ```int```egers and others.

All the presets are saving to separated scriptable objects. You can have few or more that objects if you wanna export it anywhere. Scriptable object may contain several types of serializable classes.

***

### Idea 4: Drag'n'drop adapters
Sometimes happens when it's easier to use interface to store some value, because type of this value contain simple interface that used in a lot of other classes. For example, we have native Unity `Text`, `TMP_Text`, `TextMeshProUGUI` and in all that classes we usually need to just read and write text.

In my mind implementation of this adapter should looks like:
```csharp
[SerializeField]
private SerializedAdapter<IText> text;
```
where text is a simple custom interface contain just one field - `string Text` with get and set accessors. In this case, we can drag'n'drop in this field all the `MonoBehaviour`-inheritors these have adapters from this class to `IText `interface.

Of course, we must to declare adapters for that classes. It won't be hard - you'll get simple abstract class which you'll must to inherit to use this logic in your custom interfaces and adapters. 

In addition, you'll got several adapters 'from box', including adapters from above classes to `IText`.


### Idea 5: Build configuration fields
Sometimes developer should make several builds with other field values. It requires a some manual work for developer like:
- Change field's value
- Make a build
- Repeat (maybe several times)

Obviously it's not so handy. 

But with this feature you can do that so simple, like:
```csharp
[BuildDependentField]
[SerializeField]
private int someValue;
```

After that, in inspector we can configure field values for all the project registered build versions (that can be configured in special editor window).

#### Special editor window
Moreover, here we can inspect all the build dependent fields and configure how much other build versions we will have, build here, configure build terminal arguments and other settings (including something low-level, maybe).

In default case (in empty project), we have just 2 build versions: **Release** and **Development**
We can't remove that versions, but we can add some other versions with custom settings, build dependent fields and names.

### Idea 6: Component builder system
There is great scope for mine and client's creativity because Unity component system by itself allows a lot, but I have some ideas how to improve it.
Sometimes we need something more abstract than specific like triggers or another things allow us not to code obvious thing again but just add component on any object.

Here are ideas like that:
* As stated above, triggers - things allow us to invoke just one method - 'Trigger()'. 
Why are we need it? Reasons are always different. For example, animators use things like that, but we need to trigger it from code. We can just use 'AnimatorTrigger' and put some information like trigger's key name and directly animator in component fields then just invoke it from UnityEvent.
* Timers. No reason to explain what timers are do.
* We can use components to traverse some trees.
* Navigation in project, scene management using some implicit logic from project like routers.
* ...

### Idea 7: Customizable router
TODO: Explain

### Idea 8: CPU Slicing
https://thegamedev.guru/unity-performance/cpu-slicing-secrets/

### Idea 9: Flexible inflection tool
I planning to add extended package with this tool based on Cyriller (https://github.com/miyconst/Cyriller) with opportunity to flex it like overriding most of key methods and using your own settings, add some tags to format strings and a lot of other features.