The Searchbar component encapsulates the search functionality, utilizing React state for managing input and dropdown visibility. It dynamically searches through the imported specialists data based on user input, displaying matching results in a dropdown. The component is modular and can be easily integrated into a larger application for user-friendly searching of specialists and tasks.

## 1. Searchbar Component

The Searchbar component is a React functional component responsible for rendering a search input field with a dropdown displaying matching results based on user input.

**State:**

* value (useState): Represents the current value of the search input.

* showList (useState): Manages the visibility of the search results dropdown.


**Event Handlers:**

* handleInputBlur(e): Handles the blur event on the search input. Closes the dropdown if the blur is not on a dropdown item.

* handleInputFocus(): Handles the focus event on the search input. Sets showList to true to display the dropdown.






