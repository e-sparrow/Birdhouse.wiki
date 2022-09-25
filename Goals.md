It would be reasonable to ask - **what do I want from this project?**
First of all, I would like to help other developers make their work **easier**. How I would like to do it is another question.

I believe that just solving the problem is not enough. Enough - to provide the end user with a tool to work with the solution, in which case, to change something if necessary. To do this, I decompose the logic very strongly and use inheritance very often.

Roadmap:
### - Step 1 - global restructure
<details>
It is very important to restructure the project for the convenience of its further support and for the convenience of the user.
At the time of this writing (25.09.2022) in my mind it looks like this:
Few common folders that contain a lot of subfolders with separated features. 
That's folders that will definitely be there:
- Common - Extensions, Helpers, other predominantly static stuff
- Customization - Tools that customize Unity editor and approves that's opportunities
- Features - Prepared implementations of frequently encountered mechanics from games and not a games or just some interesting features that not so common and maybe occur only in this library
- Mono (temporary thing) - code based on MonoBehaviour class or can be used with Unity only
- Tools - Usually some lower level things like work with serialization and other usable things
</details>