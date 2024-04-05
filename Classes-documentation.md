# Welcome
to a documentation page for all the classes my projects uses. I decided to split it away from Python files to introduce more clarity and clutter the other documentation page
***

# class RAMManufacturer

## constructor
The constructor can work in two ways: 
* take keywords 'human name' and 'js_name' (both strings) OR
* take keyword 'init_dict' (dictionary)

As a result, self.__human_name and self.__js_name are assigned to the object in any of those cases<br>
In both cases, self.human_name and self.js_name properties will be accessible through the property decorator, restricting access to the actual private values

## fetch_all()
this function is available with two outputs: fetch_all_as_dictionary and fetch_all_as objects with corresponding return types (the latter is not used anywhere yet)

## dunder methods
when **comparing** two objects, only objects of the RAMManufacturer instance are allowed to compare with each other. For them to be equal, both their human_name and js_name have to be identical to that of another <br>
the **representing** of the object is ~~self-explanatory~~ as simple as showing the class name and both human_name with js_name