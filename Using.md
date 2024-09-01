# Custom scopes
All custom scopes must be inherit from org.thesalutyt.js.api.scope.Scope. In class you can make all you want, but keep in mind what all methods you want to see in JS could not have custom data types in arguments. Interpreter wouldn't resolve it.<br><br>

## Adding custom scope to global scope<br>
To add your custom scope to global scope write this after Interpreter initialization:<br>
`yourInterpreterVar.addScope(new YourCustomScope());`<br>
After all scopes added write this:<br>
`yourInterpreterVar.initScopes()`<br><br>

# Custom Environment
All custom environments must inherit from org.thesalutyt.js.api.AbstractEnvironment.<br><br>

# Interpreter
Interpreter class - org.thesalutyt.js.api.interpreter.Interpreter.<br>
## Initialization<br>
`Interpreter yourInterpreterVar = new Interpreter(yourEnvironmentVar);` - Creates interpreter instance based on your environment.<br><br>

## Using<br>
`yourInterpreterVar.executeString("Script.log('Hello World!')")` - Executes string with source name `<cmd>`.<br>
`yourInterpreterVar.executeString("Script.log('Hello World!')", "CoolSource")` - Executes string with custom source name.<br><br>

# Running scripts
Before running script you need to create instance of org.thesalutyt.js.script.Script like this:<br>
`Script scriptInstance = new Script("your/scripts/root/dir/");`<br>
Then run script:<br>
`scriptInstance.runScript("script_name.js");`<br><br>

# JSON<br>
[Class Saver](https://github.com/thesalutytdev/JSHelper/wiki/Using#class-saver) and [Serializer](https://github.com/thesalutytdev/JSHelper/wiki/Using#serializer) uses Gson(Google Library) but [JSON](https://github.com/thesalutytdev/JSHelper/wiki/Using#json-1) uses inluded in java libraries.<br>
## Class Saver<br>
`restore(String json, Class<?> clazz)` - Restores class from JSON string.<br><br>
`save(Class<?> clazz)` - Returns JSON string with class in it.<br><br>
`save(Object object)` - Returns JSON string with object in it.<br><br>
`restore(String json)` - Restores object from JSON string.<br><br>

## Serializer<br>
`listToJson(ArrayList<?> list)` - Returns JSON string of with ArrayList in it.<br><br>

`jsonToList(String json)` - Restores ArrayList from JSON string.<br><br>

`objectToJson(Object object)` - Creates JSON string based on your object.<br><br>

`mapToJson(HashMap<?, ?> map)` - Turns HashMap to JSON string.<br><br>

`jsonToMap(String json)` - Restores HashMap from JSON string.<br><br>

## JSON<br>
JSON also is Scope. All methods below you can use in scripts.<br><br>
`stringify(Object object)` - Stringifies object.<br><br>
`parse(String str)` - Returns object parsed from JSON string.<br><br>
`parse(String str, Boolean strict)` - Returns object parsed from JSON string.<br><br>
`dump(String filePath, Object json)` - Dumps JSON object into file.<br><br>
`load(String filePath)` - Returns JSON object from file.<br><br>
`load(String filePath, Boolean strict)` - Returns JSON object from file.<br><br>
`readFile(String fileFullPath)` - Returns contests of file. Throws FileNotFoundException.<br><br>