# How to set up Hobby Helper
1. Download and navigate to the folder labeled app.
2. Run `npm install` to install dependencies from package.json.
3. Enter `meteor npm run start` to start the program.
4. Open `localhost:3000` in your web browser and enjoy!

# Hobby Helper Features/How to Use

## Login Page
![login](https://github.com/ics-427-team-readme/hobby-helper/blob/master/images/login%20page.PNG)
1. There are two default accounts: an admin account and a user account.
* For admin account username: `admin@foo.com`, password: `changeme`.

* For user account username: `john@foo.com`, password: `changeme`.
2. You can create an account and also reset the password if needed.

## Hobby List
![hobby list](https://github.com/ics-427-team-readme/hobby-helper/blob/master/images/hobby%20list.PNG)
1. From here you can view the hobby categories you created with information such as last updated and statistics.
2. You can also edit and delete hobbies by clicking on their respective buttons.
3. By clicking on the hobby category you will be sent to the Hobby Kanban Board for that category.

## Hobby Kanban Board
![kanban board](https://github.com/ics-427-team-readme/hobby-helper/blob/master/images/kanban%20board.PNG)
1. Here you can view information about what hobbies specific to the category are.
2. You can add items using `add item` button and delete items by clicking the `trash can icon`.
3. You can move items between backlog, current, and completed by using `arrow buttons` or by editing the status in the edit screen.
4. You can edit the description of a hobby by clicking the `edit button` and typing in text.

## Statistics
![statistics](https://github.com/ics-427-team-readme/hobby-helper/blob/master/images/statistics.PNG)
1. Here you can add a review or rating to specific hobbies.
2. You can edit the review and rating by clicking the `blue edit icon`.

# Security 
![security](https://github.com/ics-427-team-readme/hobby-helper/blob/master/images/security.png)

In the event a password is forgotten the user may enter their email address linked to their account. After this, they will receive their security question. After answering the question correctly the user will be able to change their password.

# Dislaimer/Caveats
While the database for accounts has encryptions, all information is stored locally through the folders and meteor Mongos databases. Note that all changes are saved to the app for inputted information.

# Copyright/Licensing
MIT License

Copyright (c) 2019

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (Hobby Helper), to deal
in Hobby Helper without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of Hobby Helper, and to permit persons to whom Hobby Helper is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of Hobby Helper.

HOBBY HELPER IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH HOBBY HELPER OR THE USE OR OTHER DEALINGS IN HOBBY HELPER.
