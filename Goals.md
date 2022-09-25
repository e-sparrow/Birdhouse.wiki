It would be reasonable to ask - **what do I want from this project?**
First of all, I would like to help other developers make their work **easier**. How I would like to do it is another question.

I believe that just solving the problem is not enough. Enough - to provide the end user with a tool to work with the solution, in which case, to change something if necessary. To do this, I decompose the logic very strongly and use inheritance very often.

Roadmap by steps:
### **[Semi completed]** Step 1 - Big refactoring
* Sort through
It is very important to restructure the project for the convenience of its further support and for the convenience of the user.
At the time of this writing (**25.09.2022**) in my mind it looks like this:
Few common folders that contain a lot of subfolders with separated features. 
That's folde* rs that will definitely be there:
  * Common - Extensions, Helpers, other predominantly static stuff
  * Customization - Tools that customize Unity editor and approves that's opportunities
  * Features - Prepared implementations of frequently encountered mechanics from games and not a games or just some interesting features that not so common and maybe occur only in this library
  * Mono (temporary thing) - code based on MonoBehaviour class or can be used with Unity only
  * Tools - Usually some lower level things like work with serialization and other usable things

* Clean unused or (and) useless code

### Step ? - Write exshaustive samples
It's so big library and samples is so good solution to help user understand that.

### Step ? - Write education module
What? Education module?

Yep. There:
* **Code-policy**.
It can be useful to guys have no commercial experience because they are don't know what code practices used there, how to structure code, how to name fields and not fields and a lot of other people. Maybe someone wants to borrow it for their projects.
* **Patterns**.
It should be useful because gamedev is a place where the problem of shitcode is especially common. 
This item will definitely help people who is just starting to work in gamedev and/or not aware of good coding practices, in particular patterns.
* ...

### Step ? - Separate Unity code from pure C# code
For the foreseeable future, I plan to make two libraries:
- For pure C# code
- For C# code that will only be used in Unity (for example, customization), which will refer to the first

### Step ? - Add russian language to wiki

### Step ??? - Make game based on this library that kill GTA 6 and where you can rob corovans