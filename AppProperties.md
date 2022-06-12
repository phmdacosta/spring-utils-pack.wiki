It loads any property file with the name set in instance method parameter. **(default name is `application.properties`)**

It also loads any derived file from the name set in `instance` method parameter, mixing all properties from this files.

The order of loads is based on file name.

### Example
If the file name is set with `application.properties`, it will load all `application<*>.properties` (starts with "application") files in project.

If we have the following file structure:

`app.properties`

> _prop.1=Prop 1_

> _prop.2=Prop 2_

`app-2.properties`

> _prop.3=Prop 3_

The final properties object will be a map with:

> _prop.1 -> Prop 1_

> _prop.2 -> Prop 2_

> _prop.3 -> Prop 3_

**PS: Any property set in more them one file, will be replaced.**

### Extention

This class can be extended to handle other types of properties file.

Just pass the name of files you want to read when call `instance` method.