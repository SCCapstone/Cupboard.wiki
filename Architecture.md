# UML Class Diagram
![UML Diagram](https://user-images.githubusercontent.com/6385983/31868108-3113c0a6-b768-11e7-9344-7f18cbe72f0e.jpg)
# Database Schema

The database that we chose is [Firebase](https://firebase.google.com/) by Google. Firebase uses NoSQL which focuses primarily on producing queries fast, rather than having the data be relational. 

Here is an example schema for our application. Any key that is followed by "_ID" is a uniquely generated ID created by the Firebase API using the `push()` function. _There may not be a reason to have unique ID's for individual foods, lists and others (not including users), so we may drop the ID's for the names of the food/list/etc... instead._
``` json
{
  "users": {
    "user_ID": {
      "username": "kcarhat",
      "password": "hunterTwo",
      "email": "kcarhart@email.sc.edu"
    }
  },
  "foods": {
    "user_ID": {
      "food_ID": {
        "name": "apple",
        "quantity": 2,
        "percent": "",
        "expiration": "2017-08-09",
        "tags": ["fruit", "red"],
        "favorite": true,
        "location": "pantry"
      }
    }
  },
  "lists": {
    "user_ID": {
      "list_ID": {
        "name": "dinner",
        "sublists": {
          "sublist_ID" : {
            "name": "Toast",
            "complete": false,
            "children": {
              "child_ID": {
                "name": "bread",
                "checked": true
              },
              "child_ID2": {
                "name": "butter",
                "checked": false
              }
            }
          }
        }
      }
    }
  },
  "recipes": {
    "user_ID": {
      "recipe_ID": {
        "name": "PB&J",
        "ingredients": ["2 slices of bread", "Peanut Butter"],
        "instructions": "Place peanut butter on bread. Place one slice on top of the other. Enjoy."
      }
    }
  }
}
```

The most common queries that will need to be made are:
* To the "Users" node to for logging in: `database.ref('users')`
* To the "Foods" node to read/write a user's stored foods:  `database.ref('foods/user_ID')`
* To the "Lists" node to read/write a user's shopping lists: `database.ref('lists/user_ID')`
* To the "Recipes" node to read/write a user's shopping lists: `database.ref('recipes/user_ID')`

# View Model
## Login Views

![](https://user-images.githubusercontent.com/14840166/31864907-bae79c06-b733-11e7-9c21-0078ac7406ca.png)

**LoginView**: This view will be the first view the user sees when opening the app, and will be used to login. It will have two TextInputs, a CheckBox, a Button, and two Text components that will link to different Views onPress. 

**PasswordRecoveryView**: This view will be displayed when the user clicks "Forgot login information" in the LoginView. This will be how the user enters in an email to get an email with login credentials. It will have a Text, TextInput, and Button Component.

**PasswordRecoveryConfirmedView**: This view will be displayed after a valid email is entered into the PasswordRecoveryView, and the Confirm button is pushed. It will have a Text and Button component.

**AccountCreationView**: This view will be displayed when the user clicks "Create account" in the LoginView. This is where users will be able to create their accounts with input from multiple TextInput components and two Button components.

**HeaderLarge**: Seen at the top of the main login screen. It will just be a Text component with the name of the app "Cupboard" in large text.

**HeaderSmall**: Seen at the top of the other views about login. Same as HeaderLarge, but a bit smaller. Actual font size details will come later.

## Main Menu Views

![](https://user-images.githubusercontent.com/14840166/31865740-aea58a30-b741-11e7-86d7-46d51bba81ac.png)

**MainMenuView**: This view will be visible upon logging in. This is how the user will navigate to and from each individual section of the app. It will have three Buttons and a Text component with onPress for logging out.

**HeaderLarge**: Will most likely be the same as used in the LoginView. Otherwise, we'll give it a new name (something like HeaderMainMenu). Will only be a text component with "Cupboard".

## My Cupboard Views

![](https://user-images.githubusercontent.com/14840166/31866164-30787ebc-b749-11e7-88bf-090e1eb552a8.png)

**HeaderMyCupboard**: The top of the My Cupboard screen. Includes a Button component for logging out and Text component that reads "My Cupboard", as well as two components we'll have to create, something like ClickableIcon, so we can change the sort or add to the Cupboard by clicking these icons.

**SearchCupboardView**: Just a view of the search box for the screen. Will be a TextInput that will change the list displayed below it depending on user input.

**MyCupboardView**: Displays the user's Food[] in their FoodManager variable. Will use a SectionList for displaying data and a Picker for changing quantity of a Food in the list.

**AdditionalInfoView**: Shown when user taps a Food in the MyCupboardView. Uses Text component to show data about Food and Button Components for adding the Food to a shopping list or editing the food.

## Manual Entry Views

![](https://user-images.githubusercontent.com/14840166/31866824-4af39a56-b753-11e7-9fab-3d0023c900d1.png)

**HeaderManualEntry**: Top of Manual entry screen. Has a Button for logging out, Text that reads "Add a food", and a ClickableIcon for opening the camera for barcode scanning.

**ManualEntryView**: View for user to enter in data for a new Food. Includes TextInputs, Picker for calendar to select expiration date, Checkbox for marking favorite, Buttons for canceling and confirming, and a custom component for the functionality described in the detailed design for the categories, called CategoryInput.

## Shopping List Views

![shoppinglists](https://user-images.githubusercontent.com/31484667/31868129-953fcbce-b768-11e7-92d3-fc928311b005.png)

**MyListsView**: View for user to create and delete shopping lists. Displays a list with user-created titles for each shopping list and includes "add new list" button to create a new list and swipe to delete functionality for removing lists which are no longer needed.

**ListView**: Shown when user taps on an item in the list.  Includes "add new item" button to add a new food item.  Here the user can create multiple lists/nested lists for the food items they need using text input. Button for deleting list which includes alert to confirm action. Each element in the list contains a checkbox which can be checked or unchecked to represent items that are needed an unneeded. 

## Recipes Views

![recipespage](https://user-images.githubusercontent.com/31484667/31868344-6338b8e0-b76b-11e7-96cc-66f4398488ff.png)

**SearchRecipeView**: Displays results of text search which includes a list of recipes. Functionality to expand recipe when tapped, displaying ingredients, rating, and additional recipe information. Button to quick add recipe to recipes list.

**RecipeListView**: Displays list of all recipes, both saved and user created. Search functionality to find recipes pulled from database, button to return to Menu screen, swipe to delete list element functionality, and "add custom recipe" button to add new recipe.  

**UserRecipeView**: Shown when "add custom recipe" button is pressed or when user-created recipe is selected. Text input functionality to create a new recipe or edit existing user recipe. Button to return to Recipes screen which also saves recipe, adding it to recipes list.

**RecipeView**: Shown when favorited recipe is selected. Displays recipe page pulled from database with ingredients, rating, and additional recipe information. Includes button to return to Recipes screen and functionality to edit recipe on long press. 
