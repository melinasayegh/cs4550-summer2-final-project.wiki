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

ALSO, a user can friend another user.
1. User logs in (you can use credentials - username: test, password: password)
1. On home page, user clicks on any recipe.
1. User clicks on the username of the creator of this recipe.
1. User clicks Add Friend.
1. The selected username is not shown on the Profile page under Friends.

***

**Use Case 2: Search**
<br/> 
1. From navigation bar, any user types in the title or keyword of the recipe they are looking for -- example, type in "cookie"
1. User clicks on the Search icon and is redirected to a page with rendered results.
1. Click on the recipe to see it's details.
<br/>

***


**Use Case 3: Domain Object Details**
<br/> 
Follow Case #2 steps... then
1. Click on any recipe shown from the results to see it's details.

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

If the user does not have the permission to create recipes... they then see their related domain objects that they've favorited under Favorites. They can also see a list of their friends.
<br/>

***


**Use Case 5: User to User Relation**
<br/> 
In the profile page, there is a side bar where you click Friends.
1. User logs in
1. User is navigated to profile page
1. User clicks Friends on left side bar
1. User is able to see a list of their friends.
<br/>

***


**Use Case 6: User Domain Object Relation**
<br/> 
A logged in user favorites a recipe. 
1. User logs in.
1. User is navigated to the home page.
1. User clicks Recipes on the nav bar. 
1. User clicks on any recipe.
1. User clicks on the heart icon to favorite it.
1. User navigates to Profile page by clicking Profile on the nav bar.
1. The favorited recipe is now shown under Favorites.
<br/>

***


**Use Case 7: Domain Object Domain Object Relation**
<br/> 
A recipe contains a list of reviews and a creator, which is a user object.
<br/> 
A user also contains a list of reviews, which are reviews that they've left on other people's recipes. The user object also contains a list of recipes, **myRecipes**, which are the recipes they have created.
A review has both a user object, of the person who created the review, as well as a recipe, which is the recipe that contains this review.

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
