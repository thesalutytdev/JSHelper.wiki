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
`scriptInstance.runScript("script_name.js");`