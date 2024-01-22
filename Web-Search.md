The Searchbar component encapsulates the search functionality, utilizing React state for managing input and dropdown visibility. It dynamically searches through the imported specialists data based on user input, displaying matching results in a dropdown. The component is modular and can be easily integrated into a larger application for user-friendly searching of specialists and tasks.

## 1. Searchbar Component

The Searchbar component is a React functional component responsible for rendering a search input field with a dropdown displaying matching results based on user input.

### State:

* value (useState): Represents the current value of the search input.

* showList (useState): Manages the visibility of the search results dropdown.


### Event Handlers:

* handleInputBlur(e): Handles the blur event on the search input. Closes the dropdown if the blur is not on a dropdown item.

* handleInputFocus(): Handles the focus event on the search input. Sets showList to true to display the dropdown.

## 1. handleInputBlur

**Purpose:**

* This function handles the blur event on the search input. It checks if the blur event is not related to a dropdown item, and if so, it hides the search results dropdown.

**Parameters:**

* e (event): The blur event object.

**Implementation:**

* Checks if the related target of the blur event exists and its class name is not equal to 'search_dropdown_item'.
* If the condition is met, it sets showList state to false to hide the search results dropdown.

**Usage:**

* This function is used as an onBlur event handler for the search input.


## 2. handleInputFocus

**Purpose:**

* This function handles the focus event on the search input. It sets the showList state to true to display the search results dropdown.

**Parameters:**

None

**Implementation:**

* Sets the showList state to true to make the search results dropdown visible.

**Usage:**

* This function is used as an onFocus event handler for the search input.

## 3. searchResults

This function performs the search operation based on the current value of the search input. It searches through the specialist data for matching results in both specialist names and individual tasks.

**Parameters:**

* None

**Implementation:**

* Retrieves the current search term by converting the input value to lowercase and removing leading and trailing spaces.
* Searches for matching tasks in each specialist, creating an array of task results with specialist name, task, and link.
* Searches for matching specialists based on names, creating an array of specialist results with specialist name, task, and link.
* Combines and returns both task and specialist results.

**Usage:**

This function is called when generating search results for rendering.

## 4. slicedResults

This variable limits the number of displayed search results by 'slicing' the array of search results. It ensures that only the first 5 results are shown.

**Parameters:**

* None

**Implementation:**

* Utilizes the slice method on the array of search results returned by the searchResults function to obtain the first 5 results.

**Usage:**

* This variable is employed when iterating through search results for rendering.

## 5. resultsRender

This variable iterates through the sliced search results and generates Link elements for rendering in the search results dropdown.

**Parameters:**

* None

**Implementation:**

* Iterates through the array of sliced search results and creates a Link element for each result, displaying the specialist's name and task.

**Usage:**

* This variable is used to display search results in the dropdown.





