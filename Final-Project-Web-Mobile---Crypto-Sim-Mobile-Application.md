**Team Members:**

Saum Yazdani (Team Leader), Ravi Teja, Harshitha Challa

**Objective:**

 For our final project, we decided to create a crypto trading app that simulates trading Bitcoin. The goal is to train the user to invest their money more efficiently - the app requires no fiat money to be spent. 

**Screen 1**

The first screen is a simple login page. No code is provided since it was used from a template upon creation of the project.

![sc1](https://github.com/SaumYazdani/Web-Mobile-FInal-Project/blob/main/output%20screenshots/p1.PNG)

**Screen 2**

Screen 2 is where the user selects how much money they would like to tart investing with

![sc2](https://github.com/SaumYazdani/Web-Mobile-FInal-Project/blob/main/output%20screenshots/p2.PNG)

**The Output**

![sc1c](https://github.com/SaumYazdani/Web-Mobile-FInal-Project/blob/main/code%20screnshots/screen1%20logic.PNG)

The code is mainly used for error handling and value validation. If the user enters 0, or no number at all, a message will appear. After the user enters a number then hits the account overview button, the value will be transported to the next screen.

**Screen 3**

Screen 3 is where the user will see their account overview and statistics. This is where all the calculations for profit loss, percent return, and return on investment are done.

![sc3](https://github.com/SaumYazdani/Web-Mobile-FInal-Project/blob/main/output%20screenshots/p3.PNG)

The initial Output

![wd](https://github.com/SaumYazdani/Web-Mobile-FInal-Project/blob/main/code%20screnshots/screen%202%20logic%20p2.PNG)

![w](https://github.com/SaumYazdani/Web-Mobile-FInal-Project/blob/main/code%20screnshots/screen%202%20logic%20p3.PNG)

As mentioned above, the code is responsible for calculating the statistics of the user. The code also makes a get request to access the bitcoin price to preform some of the calculations. The majority of the code is refreshed every 1 second to get an updated bitcoin price, and thus an updated statistics view. Finally, we will pass all the necessary values to the next screen so that they can be manipulated. 

**Screen 4**

Screen 4 is where the user will be able to spend the balance they entered on bitcoin. This is also where they can sell however much bitcoin they'd like. Their remaining balance and bitcoin ownership amt are updated with each sale/purchase.

![sc4](https://github.com/SaumYazdani/Web-Mobile-FInal-Project/blob/main/output%20screenshots/p5.PNG)

Output after purchasing $45,000 worth of btc.

![wee](https://github.com/SaumYazdani/Web-Mobile-FInal-Project/blob/main/code%20screnshots/screen%203%20logic%20p3.PNG)

Similarly to part 2, we are accessing the api and parsing the JSON response to get the btc price for later calculations.

![c](https://github.com/SaumYazdani/Web-Mobile-FInal-Project/blob/main/code%20screnshots/screen%203%20logic%20p4.PNG)

Next we set the chart with an incrementor and the bitcoin price. 

![3](https://github.com/SaumYazdani/Web-Mobile-FInal-Project/blob/main/code%20screnshots/screen%203%20logic%20p6.PNG)

The bulk of the code for part 4 is the logic for buying and selling. We need to check many different cases to ensure no error occurs and that the program displays the proper error message.

![dw](https://github.com/SaumYazdani/Web-Mobile-FInal-Project/blob/main/code%20screnshots/screen%203%20logic%20p7.PNG)

Finally, the values are returned to screen 2 for calculations.

![sc23](https://github.com/SaumYazdani/Web-Mobile-FInal-Project/blob/main/output%20screenshots/p7.PNG)

Account overview page after purchasing $45,000 in bitcoin and selling .017285 of it (to get an even .8). Statistics are updated.

[Final Project Video Presentation Link](https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=d9527335-ec18-4c01-82ab-ad250029a102)