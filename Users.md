The Users page lists all registered users. It lists their username, name, and their avatar. The user is redirected here when they log in. This page is very similar to the List Component. From here, the user is able to delete a user. On the .html page, once the button 'Delete' has been clicked, the 'onDeleteUser' is called. The user's id is passed in as a parameter. 

The 'onDeleteUser' function is located in the .ts file. Here, the user is deleted from the database. The page is then refreshed by calling 'ngOnInit'. In the aforementioned function, the any and all user's data is retrieved again from the database.

![](https://github.com/kevinniland97/G00342279-App/blob/master/src/github_images/Capture9.PNG)

As you can see from the below image, the user 'kevin_niland' has been deleted. 

![](https://github.com/kevinniland97/G00342279-App/blob/master/src/github_images/Capture13.PNG)