Hey! It's page about generators - Birdhouse feature allows you to generate objects of other types by single rules. 
For example I created routine sample script "_PlayerPrefsGenerator_", you can see it in namespace "Birdhouse/Common/Reflection/Generators".

### How to use? 
Simple as possible - you just override one method - "_TryGetParameterResult_". It's method returns boolean value that true if that parameter correct and false otherwise, gets ParameterInfo and returns any object you will fill in constructor if parameter is correct.

You can see simplest implementation in example class - here we fill PlayerPrefs values in generated class. For example, we can do same but with remote config values or values from some dictionary/database. It's really usable. 