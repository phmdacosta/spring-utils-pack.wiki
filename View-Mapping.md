View mapper was created to make it easier to convert a model object into a view object to expose.

Basically, what the mapper does is to get from source object all field values and save into target object.

### Creating view class
View class can be created using the same names for its fields as the model one.

If the view class needs to have fields with names different from the model, it will be necessary to use some `annotations` to guarantee the mapping of the fields.

### Annotations
To signal to the mapper that there are annotations to verify, we need to annotate the class with the `@View` annotation.

To map fields with different names, use `@MappingField` annotation.
There are also annotations like `@MappingCollection` that helps the mapper to map collection fields correctly.

### Example
Model class:
![model_class](https://user-images.githubusercontent.com/9066474/177217751-e9c01383-faf7-4596-a35a-32b0faa273eb.png)

View class:
![view_class](https://user-images.githubusercontent.com/9066474/177217776-69611c85-b2e9-474c-8d25-4d7556861bdd.png)

