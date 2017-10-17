Any list items marked with an **(N)** are new ideas that are not represented in the design images. Any functionalities that are in the design images but not in this list have been either removed or edited. **CRUD** is an acronym for "create, read, update, delete".

1. User can login ([Login Screen](https://user-images.githubusercontent.com/14840166/31062875-ee5b4396-a6fb-11e7-8107-02dd32f83e6c.png)):  
  1.1 Create login (credentials stored in Firebase).  
  1.2 Toggle option to stay logged in.  
  1.3 Request forgotten login credentials to be sent to a registered email.  
2. User can access main menu upon login ([Main Menu](https://user-images.githubusercontent.com/14840166/31062923-5dbe7550-a6fc-11e7-8574-b923f944fa36.png)):  
  2.1 Navigation buttons to "My Cupboard", "Recipes", and "Shopping List" Screens from the Main Menu Screen.  
  2.2 Buttons lead to separate, individual screens.  
  2.3 User can logout from Main Menu Screen.  
3. CRUD functionality for My Cupboard ([My Cupboard Screen](https://user-images.githubusercontent.com/14840166/31062944-96b5d812-a6fc-11e7-8fdf-09baf45df71d.png)):  
  3.1 User can navigate back to the Main Menu screen.  
  3.1 Items in My Cupboard stored in Firebase.  
  3.2 Items in My Cupboard displayed in a list view  
  &nbsp;&nbsp;&nbsp;&nbsp;3.2.1 User can change sort-by by tapping ellipses at the top  
  3.3 Search box at the top of the list  
  3.4 Create more items in My Cupboard with link to Manual Entry Screen  
  3.5 Delete an item already in My Cupboard by swiping left and pressing “delete”  
  3.6 Tapping on an item will show more information, as well as reveal button to add the item to a shopping list or edit the item  
  3.7 Editing an item takes the user to Manual Entry Screen with the item’s previous information already filled in  
  3.8 Adding an item to a shopping list from My Cupboard only notifies user that the item has been added, does not take to shopping list screen  
4. User can enter items manually ([Manual Entry Screen](https://user-images.githubusercontent.com/14840166/31063011-56464d92-a6fd-11e7-8efd-740ca90c0fb2.png)):  
  4.1 Enter name of item (food/ingredient) using keyboard. (Items are just Strings that the user types in)  
  4.2 Enter expiration date using keyboard or selecting date on calendar.  
  4.3 Mark item as favorite with check box.  
  4.4 Add item to one or many categories for filtering and sorting items in “My Cupboard". These categories act as tags for easy searching (User can create categories).  
  4.5 Can remove a category (tag) from the item.  
  4.6 Cancel entry and return to “My Cupboard” by pressing return arrow or by pressing “Cancel” button  
  4.7 Confirm entry by pressing “Save” button (changed from "add").**(N)**  
  4.8 Button to go to Barcode Scanner screen.  
5. User can manage shopping lists ([Shopping Lists Screen](https://user-images.githubusercontent.com/14840166/31063049-b20f0e66-a6fd-11e7-85e3-50c3d5611dac.png)):  
  5.1 View, add, and delete shopping lists from the main shopping list screen.   
  5.2 Swipe (or long press) to delete list.  
  5.3 User can edit shopping lists.  
  5.4 Edit title of specific shopping list. **(N)**  
  5.5 Button to delete list from shopping list edit screen.  
  5.6 List items contain a name field and checkbox.  
  5.7 Sublists can be created.  
  5.8 User can navigate back to main shopping list screen.  
6. User can search and manage recipes ([Recipes Screen](https://user-images.githubusercontent.com/14840166/31062970-e24e8350-a6fc-11e7-816e-9c4eeb87997b.png)):  
  6.1 CRUD for recipe list  
  6.2 User can search for recipes gathered from API.  
  6.3 Upon search, user is taken to separate screen with accordion style layout.  
  6.4 Recipes found in search display their required ingredients, steps to make it, and rating.  
  6.3 User can add recipes to favorites by clicking an icon.  
  6.4 User can manually add and edit recipes.  
  6.5 User can additionally edit recipes downloaded from the search.  