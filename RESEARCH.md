Research topics for our project:

***
## Topic 1:
* Home page: currently in-stock listings sold by FBA business
* (Employee) My Jobs: currently assigned tasks, increase/decrease workload, task deadline, task material requirements, wage, total pay
* Profile: user image, (employee) terms of contract, address, email, phone number, employer-subsidized-inventory stock
* Admin: manage/CRUD users, assign jobs, send push notifications to update employer-subsidized-inventory to ensure no employee or contractor runs out of materials.

### Problem Statment
In 2018, more and more entrepreneurs are drawn towards Amazon FBA as a “get rich quick” or simply as a passive income source. Most people, unfortunately, find themselves at the back end of the search results, but those who find success often have difficulties managing their inventory, despite all of the important sales data being accessible through Amazon reports. Manufacturers need adequate lead time, production time, and shipping time, and Amazon processing time must be considered as well. Dropped inventory can result in thousands of dollars in lost sales in a short period of time. This platform will streamline FBA inventory management for small FBA businesses.

### Target Audience
The target audience for this platform is anyone running/involved in the operations of an FBA business. Specifically, this platform would be helpful to those running FBA businesses who find themselves having trouble with inventory management, or who have experienced dropped inventory and resulting in lost sales. 

### Solution Proposal
The application proposal will be to create a web app to add a few extra levels of safety and safeguard against inventory running out of stock. Firstly, this platform will allow a small business owner to interact with their contractors, manufacturers, or employees, and to facilitate the assignment of tasks to all relevant parties. Secondly, the platform will allow the contractors or manufacturers to respond that either the suggested deadline will be met, will need to be extended, or can be shortened. Finally, the platform will access Amazon MWS (Marketplace Web Service) API to create the most accurate sales data estimation model possible.

### Data Source
Amazon MWS provides sellers with an interesting asynchronous XML request API, which can be used to track anything from individual orders, to orders by ASIN, to remaining inventory, etc. All functionality and data provided by the Seller Central back-end can also be accessed through the Amazon MWS API endpoints, which ensures that the API and webapp provide all the same necessary functionality which is already present on the seller central platform.

***
## Topic 2:
* Home page: featured recipes, highly-rated users, cooking/health tip or trivia of the week 
* Search: by diet, meal, cuisine, ingredient
* Profile: user image, about me, collections/favorites, friends, photos, recipes/reviews
* Recipe: image, name, creator/user, tags, ingredients, instructions, reviews/ratings, similar recipes

### Problem Statement
The experience of recipe sharing networks is one that can be highly enjoyable and rewarding for all types of foodies in this world. However, for those foodies with specialized diets for reasons from religious to ethical to medical, they usually find themselves not as considered in those network spaces. For example, a typical “health” category such as on allrecipes.com might mention the commonly known diets  catering to “diabetes” or “gluten-free”. But there are numerous other health conditions and illnesses that also exist with particular requirements. Like people with ADHD are recommended to ensure adequate intakes of protein, zinc, and vitamin B. People taking a prescription for the blood-thinner Warfarin need to avoid vitamin K. If these specifications are already set in a database, then users would no longer have to painstakingly analyze recipes themselves with their health at risk.

### Target Audience
This application will be suitable for the user just scrambling to find a quick dish to prepare for a particular occasion as well as the user passionate about establishing genuine connections with other like-minded cooking-obsessors. Users of all ages, backgrounds, and skill levels will be welcomed and designed for, though those users with specialized diets will especially feel included. A specialized diet can mean any diet structured with restrictions, requirements, or guidelines. 

### Solution Proposal
This application will be designed specifically to focus on inclusion for these groups with specialized diets who are often marginalized by popular recipe sharing networks. There will be allowance for a vast number of possible diets ranging from religious to ethical to medical. With a nutritional tagging system in place, users will have the flexibility to combine different diet searches to be further tailored to their needs. By creating this application as a networking space that permits rating, reviewing, and friending features, those focused users will be able to actively engage with one another and become empowered by a unique sense of community. They will also be exposed to inspiration far beyond their local limits.

### Data Source
Recipe data for this application will be sourced from FOOD API by spoonacular.com. FOOD API possesses over 360,000 recipes along with their corresponding nutritional analysis. The API allows searches for recipes by ingredients, nutritional requirements, and UPC product lookup. Specific functionality potentially useful for this application are also classify a recipe’s cuisine, get ingredient substitutes, and retrieve food trivia and jokes. Storing data is not supported by this API so a local database will have to be implemented.

***
## Topic 3: Spotify Client App
* Login page
* Registration page
* Home page - view of playlists, recommendations, and ratings
* Profile page
* Recommendations page
* Ratings page (both what you’ve rated and what friends have rated)
* Playlist page

### Problem Statement
There are millions of Spotify users and while it is possible to connect a user’s account to Facebook, there isn’t much functionality between users that are “friends”. Spotify users can create collaborative playlists with other users and “follow” their friends to see their public playlists or what the latest song they listened to/are currently listening to is. They can’t, however, recommend a song or a playlist through the app to the users they follow or even see which songs friends have liked. There is no social media experience where users can leave reviews of songs or share a song with a friend through the app.

### Target Audience
The target audience for this web app is Spotify users who want to be able to share music they like with their friends. The app provides a social experience for music listeners who want to see not only what their friends are currently listening to, but what songs they rated and how.

### Solution Proposal 
The proposed solution is to create a web app that serves as a Spotify Client App for users to share content with their friends. Users will be able to create playlists of songs just like in the current Spotify app; however, they will also be able to recommend playlists to friends as well as individual songs. They will be able to rate and leave reviews of songs or albums, and there will be a page where their friends can view them. Users will be able to discover new music by interacting with other through this network. 

### Data source
The Spotify Web API is a RESTful API that provides access to endpoints for not only retrieving albums, artists, and playlists, but also to retrieve a user’s saved data, who they follow, and their most listened to artists and tracks. There are three different authorization flows, one which requires registration and authorization to access user’s data, including what they’re listening to.


