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

Deze functie voert de zoekoperatie uit op basis van de huidige waarde van de zoekinvoer. Het zoekt door de specialists-gegevens naar overeenkomende resultaten in zowel de namen van specialisten als individuele taken.

**Parameters:**

Geen

**Implementatie:**

* Haalt de huidige zoekterm op door de invoerwaarde om te zetten naar kleine letters en spaties aan het begin en einde te verwijderen.
* Zoekt naar overeenkomende taken in elke specialist, en maakt een array van taakresultaten met specialistennaam, taak en koppeling.
* Zoekt naar overeenkomende specialisten op basis van namen, en maakt een array van specialistenresultaten met specialistennaam, taak en koppeling.
* Combineert en retourneert zowel de taak- als de specialistenresultaten.

**Gebruik:**

Deze functie wordt aangeroepen bij het genereren van zoekresultaten voor het renderen.

## 4. slicedResults

Deze variabele beperkt het aantal weer te geven zoekresultaten door de array van zoekresultaten te 'slicen'. Het zorgt ervoor dat alleen de eerste 5 resultaten worden weergegeven.

Parameters:

Geen

**Implementatie:**

Gebruikt de slice-methode op de array van zoekresultaten die wordt geretourneerd door de functie searchResults om de eerste 5 resultaten te verkrijgen.

**Gebruik:**

Deze variabele wordt gebruikt bij het doorlopen van zoekresultaten voor het renderen.






