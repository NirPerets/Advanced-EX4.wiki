# Here is The Android app page
## How To Build the environment
### TCP Server
```
cd Server
cd tcpserver
make
./server
```
###Node Js Server
```
cd Server

cd server
npm install
$env:NODE_ENV="local"
node app.js
```
###Create the MongoDB DataBase
1. Create a new connection with this connection string: 'mongodb://localhost:27017/'
2. Create a database called Youtube
3. Create three collections: 'users', 'categories', and 'movies'
4. Download the JSON files from the 'DB' directory:
   * 'Users.json'
   * 'Categories.json'
   * 'Movies.json'
5. Import them accordingly to the MongoDB collections.
##About the project
###Home page
*when you open the app you will see the home page. there you can move to sign in page or sign up page.
![Screenshot_20250215_161852](https://github.com/user-attachments/assets/35ae55ae-3029-4943-832d-0feaddf19031)

##Sign up
*choose and enter your password and email,enter your details and add a photo of you
![Screenshot_20250215_162025](https://github.com/user-attachments/assets/d729d088-8b70-4ac6-b325-c2e99330f1e4)


##Login Page
*you will need to enter your email and password and enter to the app.
![Screenshot_20250215_161956](https://github.com/user-attachments/assets/f7fc57b5-b198-477d-b3a5-d894261b0dbd)

##After Login Page
*after you login to the app. you will see all the movies sorted by categories. in the top you will see a small menu with dark mode button,search and profile picture.
there will be a random movie that will play under the menu bar.
![Screenshot_20250215_162058](https://github.com/user-attachments/assets/f28e7d8d-a0e9-4fed-ac5c-a13e41ba4707)
##Movie details page
*by click on a movie you will enter the movie details page.
you will see the recomendations movie that suggsts by this movie.
![Screenshot_20250215_162115](https://github.com/user-attachments/assets/8c49e68e-c1df-47f1-a17e-eae9cbac94ed)
##Play movie page
*by click the play button you will start watch the movie
![Screenshot_20250215_162137](https://github.com/user-attachments/assets/5c1352cc-f2d2-4c73-81c9-075fee4017a0)
##Search page
*by click the search logo in the top menu on the home page, you will enter a search page
![Screenshot_20250215_172736](https://github.com/user-attachments/assets/e45b3da0-f210-45d8-9095-2086255c7f64)
##Managment page
*if you will enter from the admin user. you can see the mangment button by clicking the profile picture.
![Screenshot_20250215_162154](https://github.com/user-attachments/assets/c9adc28a-4674-4fd7-8ab4-e923dfdce410)
there you have a lot of options add a movie,delete a movie,add a category,delete a category and more.
![Screenshot_20250215_162208](https://github.com/user-attachments/assets/57bd1eb2-1f4f-4db5-8f37-376c6899e0d3)
####Add a movie
![Screenshot_20250215_162219](https://github.com/user-attachments/assets/84f0af9b-0c18-4ef8-93dd-652feb92c9a8)
###Delete a movie
![Screenshot_20250215_162239](https://github.com/user-attachments/assets/ad99e1d9-7eca-495a-9189-b7e5fd2621b4)




