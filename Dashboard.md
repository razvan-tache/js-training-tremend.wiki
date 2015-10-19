# Dashboard project

## Project description

The "Dashboard" project aims to help the trainees better understand the JavaScript language.

## Tasks

The tasks for the dashboard project are as following:

### Version 1
#### Task description
* Display every item in the items array:
  * Display the item id
  * Create a checkbox for each item
* Create a master checkbox which on select/deselect selects/deselects each item checkbox

#### Restrictions
* Use of functions, libraries, frameworks is prohibited
* This task should be implemented using:
  * Chapters (1 to 4)
  * One anonymous function for the master checkbox
  * Your creativity
  * document.createElement method
  * element.addEventListener method
  * element.setAttribute method
* The nesting of the item data should be visible

#### Suggestions

For the master checkbox you can create a checkbox and attach an event listener on the event: "change"

For the creation of elements you can use document.createElement("tag") which creates an element of type tag.

To set an attribute to an element you can use element.setAttribute.

### Version 2
#### Task description
* Display every item in the items array:
  * Remove the item id
  * Display item name
  * Display item details
  * Display item file types:
    * Display filename
    * Display extension
    * Display distributions
      * Display distribution name
      * Display price

#### Restrictions
* Use of libraries, frameworks is prohibited
* This task should be implemented using:
  * Chapters (1 to 5)
  * Your creativity
* The nesting of the item data should be visible


#### Suggestions
* You should use as many functions as possible to better structure your code

### Version 3
#### Task description
* Display every item in the items array
  * Display the collections
    * Name with a data-col-id = id attribute
    * An "Add to a new collection" button (without any functionality)
  * Display the tags
    * Name with a data-tag-id = id attribute
    * An "Add a new tag" button (without any functionality)
  * Display the parts (related items)
    * Name with a data-part-id = id attribute

#### Restrictions
* Use of libraries, frameworks is prohibited
* This task should be implemented using:
  * Chapters (1 to 5)
  * Your creativity
* The nesting of the item data should be visible

#### Suggestions
* You should use as many functions as possible to better structure your code

### Version 4
#### Task description
1. Add a new tag button:
	1. On click:
		1. button dissapears
		2. A new input shows up (role = tag name)
		3. Save button appears
			1. On click
				1. Find if the tag exists:
					1. If found return the tag object
					2. Else create a new tag object and return it
				2. The input + button will dissapear
				3. The "Add a new tag button" reappears as the last element in the list.

2. Add to collection
  1. Be creative
  
#### Restrictions
* Use of libraries, frameworks is prohibited
* This task should be implemented using:
  * Chapters (1 to 5)
  * Your creativity
* The nesting of the item data should be visible

#### Suggestions
* You should use as many functions as possible to better structure your code
* In the function callback the 'this' object will point to the element that triggered by event.
## Bonus

You can further enhance the Dashboard application by implementing these bonus tasks:

* Code refactor:
  * Move logic to functions
  * Use comments for unclear chunks of code
  * Document each function
* Style the dashboard application

## Notes

1. The dashboard application would have at the end of each stage only the functionality specified in the documentation (eg. Tasks.version2 should only have the logic functionality specified till tasks.version2 inclusive).

2. The implementation of the tasks should be made incrementally.
