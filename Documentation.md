# Welcome 
to the Project Documentation page! Here you will find my attempts in documenting code as I go, since this is the first time I have to properly document my code. Let's see how it will go

## provantage_ram.py
A file which scrapes data from provantage.com database. Currently in active development

### class RAMManufacturer

#### constructor
The constructor can work in two ways: 
* take keywords 'human name' and 'js_name' (both strings) OR
* take keyword 'init_dict' (dictionary)

As a result, self.__human_name and self.__js_name are assigned to the object in any of those cases<br>
In both cases, self.human_name and self.js_name properties will be accessible through the property decorator, restricting access to the actual private values

#### fetch_all()
this function is available with two outputs: fetch_all_as_dictionary and fetch_all_as objects with corresponding return types (the latter is not used anywhere yet)

#### dunder methods
when **comparing** two objects, only objects of the RAMManufacturer instance are allowed to compare with each other. For them to be equal, both their human_name and js_name have to be identical to that of another <br>
the **representing** of the object is ~~self-explanatory~~ as simple as showing the class name and both human_name with js_name 

### generate_link()
takes parameters as a dictionary of strings and returns a full HTML link with parameters being replaced with provantage.com codes (they have a very silly system of codes). In general, it works as "every key is assigned to An, and every value to Vn", where n ∈ N (no zeros for you, my friend). The human parameter is converted to a provantage code using a [dedicated function](###human_param_to_provantage_code)

### human_param_to_provantage_code
takes human_param variable of string type and converts it into a silly code (I'll call those provantage codes like that, get used). For now, not all the filters are converted this way, but I don't need more for now, and I'll add them when necessary

### aLinkMCCopy & aLinkCopy
these are just JavaScript subroutines which were used on the website, which I converted into Python and just left them as legacy, though I might need them in the future, who knows<br>

***
## techpowerup.py
This script that parses CPUs and GPUs data from techpowerup.com database through requests and BeautifulSoup. Luckily, since the website is the same for both the components, the process of fetching is the exact same and filters are the only things that change

### parse_labels()
Takes link as a string argument and returns a list of type bs4.element.Tag

### get_labels_with_values()
Takes a name of a component as a string (only “CPU” and “GPU” are accepted) and returns a dictionary of {str: list}

### get_component_list()
Takes the name of the component as a string, an optional sort_by parameter as a string, and params as a dictionary. The component name is also only “CPU” and “GPU”
This function takes filters from the database, creates a query link from the given params dictionary, and returns a dictionary with the name of the component as a key and a list of all components that were queried as a value. This value by itself is a list of dictionaries

### get_cpu_socket
is a silly function that will be removed the class CPU very soon

***
## 

***

And that's it for now, but I'll add more soon