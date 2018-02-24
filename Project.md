# Problem Statement
Nowadays, ordering meal via the Internet is more and more popular. There are two main characters in the online ordering: chef and customers. As a chef, he has lots of customers with different preferences and styles. Thus, they should change the recipe and ingredient in that through time to follow their customers. On the other hand, customers want to order meal as they like. My project's goal is to achieve both customers and chefs' requirement and make a online ordering meal system.

# Solutions
There are three user roles in my system: chef, customer and admin.
There are three domain objects in my system: recipe, cuisine style and ingredient.
### User Goals
As a chef, he can sign in as a chef account. He can view the order that customers confirmed and decide whether accept that order or not. Most importantly, he can update the recipe and ingredient in that recipe to follow the need of customers.
As a customer, he can view the recipe and make decision whether ordering. He can make payment after he has ordered. He can vote for the specific recipe. And also, he can choose the cuisine style as his favorite.
As a admin, he can update/delete/insert/view the customers and chef's account and do the same thing to every tables and relations.
### User to user
chef can send messages to customers and he can decide whether to accept the specific order that customer made.
customer can send message to chef and vote for the chef.
### User to domain object
chef add ingredient. Chef add recipes. 
Customer make payment, view the recipes and make order and select specific cuisine style as his favorite.
### Domain object to domain object
Recipe includes ingredient. Recipe is a kind of cuisine style.
Ingredient is a kind of recipe and is in cuisine style.
Cuisine style includes kinds of recipes and lots of ingredient.
# API
The Yummly Recipe API lets you integrate recipes and faceted recipe search into your websites or mobile applications. Since Yummly understands the recipe ingredients, diets, allergies, nutrition, taste, techniques, we can connect your users with the best recipes available for their unique food preferences. As the chef can update the recipes, they will use the API to get data. As we all know, Postman supports every stage of the API lifecycle. Through design, testing and full production, Postman is there for faster, easier API development—without the chaos. We will use Postman to acquire the data and complete the project.


