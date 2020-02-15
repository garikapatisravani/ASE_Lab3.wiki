Welcome to the ASE_Lab3 wiki!

Implementation steps: 
1. Created the login, register and nutrition components.
![https://github.com/garikapatisravani/ASE_Lab3/blob/master/images/1.png](https://github.com/garikapatisravani/ASE_Lab3/blob/master/images/1.png)
2. We have created four route definitions in the app-routing-module.ts file.
 
![](https://github.com/garikapatisravani/ASE_Lab3/blob/master/images/2.png)
3. router outlet serves as placeholder marking the place in the template where the router is expected to show the components for that outlet.
 
4. A user needs to login to view the nutrition page. For authentication we created the Authentication service
 

5. To display the calories and serving weight in grams, we have used the following API.
'https://api.nutritionix.com/v1_1/search/'+this.searchString'?results=0:1&fields=*&appId=9316e68c&appKey=%2021f516ff993899c6fad07c6d309d6845'
 

6. Text to speech API works only when we include the script tag in index.html
 
Output Pages:
User first need to register by providing the below details and the entered information is stored in the local storage.
 
The user enters the username and the password to login. User will be able to login only when he enters the valid credentials.
 
Once he logins, he will be able to see a nutrition app template.
 
When the user searches for the food item, the nutrition details of the food item will be displayed.
 
When we click on logout it should be routed to login component.
