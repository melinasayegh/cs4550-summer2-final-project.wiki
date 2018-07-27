# UML
![](https://ibb.co/d0HSeT)
# Relationships
class modeling user: User
<br>
classes modeling user roles: Admin, Registered User
<br>
classes modeling domain object(s): Recipe and Review
<br>
one to many relation: user to recipe when CRUD a recipe to their list of recipes; many reviews to one recipe
<br>
many to many relation: user to recipe when favoriting a recipe (any user can favorite any recipe); 
<br>
aggregation: a recipe to tag
<br>
composition: a review can not exist without a recipe
<br>
generalization: a general User class with 2 specializations (Admin or Registered User)
<br>
relation between users: user can add other user as friend
<br>
relation between domain objects: reviews of a recipe
<br>
relation between users and domain objects: user can CRUD a Recipe; user can CRUD a review
<br>
enumeration: strings of Tag types (i.e. Vegetarian, Vegan, Gluten-Free...)
