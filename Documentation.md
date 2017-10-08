# log.err
## Arguments
*  text: The stuff to print out. Must be a string
* *args: Passed directly to the print function.
* **kwargs: Passed directly to the print function.
## Returns
Returns nothing.
## Usage
```
import log
log.err("an error has occurred")
```

---

# log.info
## Arguments
*  text: The stuff to print out. Must be a string
* *args: Passed directly to the print function.
* **kwargs: Passed directly to the print function.
## Returns
Returns nothing.
## Usage
```
import log
log.info("you need information")
```

---
# log.success
## Arguments
*  text: The stuff to print out. Must be a string
* *args: Passed directly to the print function.
* **kwargs: Passed directly to the print function.
## Returns
Returns nothing.
## Usage
```
import log
log.success("you succeeded!")
```

---

# log.warn
## Arguments
*  text: The stuff to print out. Must be a string
* *args: Passed directly to the print function.
* **kwargs: Passed directly to the print function.
## Returns
Returns nothing.
## Usage
```
import log
log.warn("it is raining, so you should enable your windshield wipers")
```

---

# log.properties
Contains properties for the logger, such as file path and line number.

## Attributes
* print_time
..* Defaults to true
..* If true, will give time stamp in `HH:MM:SS` 24-hour format
* print_file_path
..* Defaults to false
..* If true, prints entire file path
..* Can be true even if print_file_name is false.
* print_file_name
..* Defaults to true
..* If true, prints file name
* print_line_num
..* Defaults to false
..* If true and print_file_name is true, the line number will be printed
* funcs
..* List of functions that will be run
..* The result of the function will be placed in brackets between the timestamp/filename and the actual log contents
..* Is initially empty

## Methods
* add_func
..* Parameters
...* func: A function to added to funcs and run as described above. Must return something that `str()` accepts.
* remove_func
..* Parameters
...* func: The function to be removed from funcs.