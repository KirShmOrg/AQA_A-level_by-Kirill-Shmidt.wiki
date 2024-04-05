# Welcome 
to the Project Documentation page! Here you will find my attempts in documenting code as I go, since this is the first time I have to properly document my code. Let's see how it will go

## provantage_ram.py
A file which scrapes data from provantage.com database. Currently in active development
 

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