# Use Cases

<br/>If the user requires being logged in, please use the following credentials: 
<br/>username: test
<br/>password: password
<br/>
<br/>To log in as an **Admin**:
<br/>username: admin
<br/>password: admin

***


**Use Case 1: User to User Relation**
<br/> 
User related to another user through reviews. A **logged in** user can leave a review on another user's recipe.
1. User logs in (you can use credentials - username: test, password: password)
1. On home page, user clicks on any recipe.
1. User scrolls down and types in a review.
1. User clicks Submit.
<br/>

***

**Use Case 2: Search**
<br/> 
Search for recipes through a Title of recipe
1. User logs in
1. From navigation bar, user types in the title of the recipe they are looking for -- type in "Brown Rice Bean Burrito Bowl"
1. User clicks on the Search icon and is redirected to a page with rendered results.
1. Click on the recipe to see it's details.
<br/>

***


**Use Case 3: Domain Object Details**
<br/> 
Clicking on a recipe routes to a page of that recipe's details. It shows the date of creation, updated, which user created it. It has a description and an image. It also has a list of directions and a list of ingredients.
1. User clicks on any preview of a recipe
1. User is able to view the details of the recipe
1. If the user is the creator of that recipe, they are able to CRUD it

<br/>

***


**Use Case 4: User Object Relation**
<br/> 
A user sees all of the recipes that they themselves have created on their profile page, under **My Recipes** on the left side bar.
1. User logs in
1. User is navigated to profile page
1. User clicks My Recipes on left side bar
1. User is able to see a collection of recipes (in preview mode) of that user's recipes
1. User is able to click on a card to see the recipe's details and/or to Edit/Delete it
<br/>

***


**Use Case 5: User to User Relation**
<br/> 
In the profile page, there is a side bar where you click My Recipes. Click on a recipe and you see all of it's details, including the reviews of this recipe. The reviews left there are how the logged in user views other users related to them -- users who have left their recipe a review.
1. User logs in
1. User is navigated to profile page
1. User clicks My Recipes on left side bar
1. User is able to see a collection of recipes (in preview mode) of that user's recipes
1. User is able to click on a card to see the recipe's details
1. Scroll down to see reviews of their recipe left by Other Users
<br/>

***


**Use Case 6: User Domain Object Relation**
<br/> 
A logged in user creates a recipe. 
1. User logs in.
1. User is navigated profile page.
1. User clicks My Recipes in left side menu. 
1. User clicks **Create a New Recipe**. 
1. User fills in the fields.
1. User clicks Create.
1. The recipe is then rendered under My Recipes in Profile and also is rendered on the Home page for any user to see.
<br/>

***


**Use Case 7: Domain Object Domain Object Relation**
<br/> 
A recipe contains a list of reviews and a creator, which is a user object.
<br/> 
A user also contains a list of reviews, which are reviews that they've left on other people's recipes. The user object also contains a list of recipes, **myRecipes**, which are the recipes they have created.
A review has both a user object, of the person who created the review, as well as a recipe, which is the recipe that contains this review.

1. After creating a recipe, (described in the last use case) the User's new recipe is added to a list of recipes called My Recipes.

Furthermore, a recipe is an object that contains a list of ingredients and a list of directions.

A recipe also contains a list of Tags, which is our enumeration.
<br/>


***


## Details for Use Cases 8 - 11
<br/> 
Log in as admin. Users have a boolean value isAdmin, that allows them to view Admin page and CRUD users and recipes. If you log in with these credentials (**username: admin** & **password: admin**), then you will see a nav link "Admin". Please click the link and there are 2 buttons at the top of the page. Clicking User allows the admin to CRUD user objects. Clicking recipe allows an admin to CRUD recipe objects.
<br/>


***

**Use Case 8: ADMIN Creates a User**
1. Log in as Admin
2. Click Admin on Nav bar
3. Click Users at the top of the screen
4. Click Create New User
4. Fill the fields that are rendered on the right side of the screen
1. Click Create
1. New user is created and rendered at bottom of left list.
<br/> 


**Use Case 9: ADMIN Lists all Users**
1. Log in as Admin
2. Click Admin on Nav bar
3. Click Users from the Nav links under the title Admin
4. A list of all users is rendered
<br/> 


**Use Case 10: ADMIN Updated a User**
1. Log in as Admin
2. Click Admin on Nav bar
3. Click Users from the Nav links under the title Admin
4. Click Edit User on a list item of a user on the left side
4. Update any of the user fields on the right side that is now rendered with that user's information
1. Click Update
1. User is updated
<br/> 


**Use Case 11: ADMIN Removes a User**
1. Log in as Admin
2. Click Admin on Nav bar
3. Click Users from the Nav links under the title Admin
4. Click Edit User on a list item of a user on the left side
1. Click Delete User
1. User is deleted
<br/>

***

More Use Cases!
# **Admin Functionality - Same goes for Recipe!!**

You can follow the same admin use cases but instead click Recipes at the top of the page instead of Users.
<br/> 
