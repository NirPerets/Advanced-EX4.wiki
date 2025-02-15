# Here is The Android app page
## How To Build the environment
### TCP Server
```
cd Server
cd tcpserver
make
./server
```
### Node Js Server
```
cd Server

cd server
npm install
$env:NODE_ENV="local"
node app.js
```
### Create the MongoDB DataBase
1. Create a new connection with this connection string: 'mongodb://localhost:27017/'
2. Create a database called Youtube
3. Create three collections: 'users', 'categories', and 'movies'
4. Download the JSON files from the 'DB' directory:
   * 'Users.json'
   * 'Categories.json'
   * 'Movies.json'
5. Import them accordingly to the MongoDB collections.

### Create the MongoDB Database
1. Create a new connection with this connection string: `mongodb://localhost:27017/`
2. Create a database called `Youtube`.
3. Create three collections: `users`, `categories`, and `movies`.
4. Download the JSON files from the 'DB' directory:
   - `Users.json`
   - `Categories.json`
   - `Movies.json`
5. Import them accordingly to the MongoDB collections.

## About the Project

### Home Page
When you open the app, you will see the home page where you can navigate to either the sign-in page or sign-up page.
![Home Page](https://github.com/user-attachments/assets/35ae55ae-3029-4943-832d-0feaddf19031)

### Sign Up
Choose and enter your password and email, enter your details, and add a photo of yourself.
![Sign Up](https://github.com/user-attachments/assets/d729d088-8b70-4ac6-b325-c2e99330f1e4)

### Login Page
You will need to enter your email and password to enter the app.
![Login Page](https://github.com/user-attachments/assets/f7fc57b5-b198-477d-b3a5-d894261b0dbd)

### After Login Page
After you log in to the app, you will see all the movies sorted by categories. At the top, you will see a small menu with a dark mode button, search, and profile picture. There will be a random movie that will play under the menu bar.
![After Login](https://github.com/user-attachments/assets/f28e7d8d-a0e9-4fed-ac5c-a13e41ba4707)

### Movie Details Page
By clicking on a movie, you will enter the movie details page where you will see the recommended movies suggested by this movie.
![Movie Details](https://github.com/user-attachments/assets/8c49e68e-c1df-47f1-a17e-eae9cbac94ed)

### Play Movie Page
By clicking the play button, you will start watching the movie.
![Play Movie](https://github.com/user-attachments/assets/5c1352cc-f2d2-4c73-81c9-075fee4017a0)

### Search Page
By clicking the search logo in the top menu on the home page, you will enter the search page.
![Search Page](https://github.com/user-attachments/assets/e45b3da0-f210-45d8-9095-2086255c7f64)

### Management Page
If you log in as an admin user, you can see the management button by clicking the profile picture. There you have a lot of options: add a movie, delete a movie, add a category, delete a category, and more.
![Management Page](https://github.com/user-attachments/assets/c9adc28a-4674-4fd7-8ab4-e923dfdce410)
#### Add a Movie
![Add Movie](https://github.com/user-attachments/assets/84f0af9b-0c18-4ef8-93dd-652feb92c9a8)
### Delete a Movie
![Delete Movie](https://github.com/user-attachments/assets/ad99e1d9-7eca-495a-9189-b7e5fd2621b4)
