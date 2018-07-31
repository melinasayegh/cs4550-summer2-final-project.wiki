# Topic: Nutritional/Specialized Recipe App
Our application will be designed specifically to focus on inclusion for these groups with specialized diets who are often marginalized by popular recipe sharing networks. There will be allowance for a vast number of possible diets ranging from religious to ethical to medical. With a nutritional tagging system in place, users will have the flexibility to combine different diet searches to be further tailored to their needs.

## Class Diagram UML
![](http://oi64.tinypic.com/21e89q9.jpg)

## Sequence Diagram UML
![](http://i65.tinypic.com/k3qfl5.jpg)

## Relationships
**Class modeling user:** User
<br>
**Classes modeling user roles**: Admin, Registered User
<br>
**Classes modeling domain object(s):** Recipe and Review
<br>
**One to many relation:** user to recipe when CRUD a recipe to their list of recipes; many reviews to one recipe
<br>
**Many to many relation:** user to recipe when favoriting a recipe (any user can favorite any recipe); 
<br>
**Aggregation:** a recipe to tag
<br>
**Composition:** a review can not exist without a recipe
<br>
**Generalization:** a general User class with 2 specializations (Admin or Registered User)
<br>
**Relation between users:** user can add other user as friend
<br>
**Relation between domain objects:** reviews of a recipe
<br>
**Relation between users and domain objects:** user can CRUD a Recipe; user can CRUD a review
<br>
**Enumeration:** strings of Tag types (i.e. Vegetarian, Vegan, Gluten-Free...)
