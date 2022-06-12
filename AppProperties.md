# AppProperties
It loads any property file with the name set in instance method parameter.
It also loads any derived file from the name set in instance method parameter, mixing all properties from this files.
The order of loads is based on file name.
### # Example
If the file name is set with "application.properties", it will load all application<*>.properties (starts with "application") files in project.

### If we have the following file structure:
app.properties
>   |-prop.1=Prop 1
>   |-prop.2=Prop 2
app-2.properties
>   |-prop.3=Prop 3

### The final properties object will be a map with:
prop.1 -> Prop 1
prop.2 -> Prop 2
prop.3 -> Prop 3

**PS: Any property set in more them one file, will be replaced.**