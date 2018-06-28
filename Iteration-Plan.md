Application Development Process

**Iteration One – Planning (Kick Off):**

1.1 Problem Formulation: 1.1.1 Scope:
• Display a daily food tracker of the food that was eaten
• By either recognizing the food using an API or inserted data
• The user will be able to know what they ate and how much (calories estimate)

1.1.2 Testing Scenarios:
• Open the app to view the current day's food that was eaten
• Open the app, and also be able to go to the past days/weeks/months that was
eaten
• Open the image of the food and see details alongside it of what it was and how
much calories based on vision API or inserted data

1.2 Solution Formulation:

1.2.1 Model:
• A calendar or list of days that have a number of pictures (foods) added
• ImageView and details below the image when clicked the specific day
• Provide information on calories based on what is inputted or the image (estimate)

1.2.2 View:
• UITableView with more research on UIImage as well within it

1.2.3 Controller:
• UIFoodTrackerView

1.3 Solution Implementation:
• Iteration 1: Planning and Kick off
• Iteration 2: Project setup
• Iteration 3: Input the image of from photo album or ask the user to take an image using the camera
button
• Iteration 3.5: Create a help view for the general information and help screen
We found that the save feature was not as simple as saving the image to a file, we would need to save the image along with the appropriate date and time in order to be able to continuously call the images. (We were stuck on this for a while)
• Iteration 4. - Implement saving feature and delete feature as the image is uploaded to tableview
• Iteration 5: Implement the datePicker in the main screen in order for the user to select day and time and be able to add the date to the meal in order to know when it was eaten.

**Iteration Two – Project set up: **

2.1. Problem Formulation:

2.1.1 Scope:
• Set up the development environment and source code repository. In addition, set up
launch screen and configure the app 2.1.2 Testing Scenarios:
• Local and remote-control repositories are set up
• The app loads with launch screen 2.2 Solution Formulation:

2.2.1 Model:
• launch image -> flaticon
• app icons -> flaticon with adjustment
• credits / copy right information

2.2.2 View:
• text on the launch screen -> UILabel
• image -> UIImageView

2.2.3 Controller:
• Default controller behavior – no custom controller

2.3 Solution Implementation:
• Set up Xcode new project using the single view controller template
• Set up the remote repository – github.uc.edu
• Configure the app (version, icons, etc.)
• Set up the launch screen
• Commit the changes

**Iteration Three – Input the image of from photo album or ask the user to take an image using the camera button**

3.1. Problem Formulation: 

3.1.1 Scope:
• After navigation of the app is complete from the main screen to the table view of the meals.
• Import image from photo library or access the camera and take photo
• Allow the user to cancel the picture selection process as well 

3.1.1 Testing Scenarios
• Be able to open the camera and take a picture and see it on the app
• Open the app and import the image from photo library
• Cancel the photo library

3.2. Solution Formulation: 

3.2.1 Model:
• UITableViewController
• Bar Button Item to add meal - Camera
• Button to pop a menu of options to use camera or photo from a library -> UIAlertAction 

3.2.2 View:
• Button (share with the menu button) to display the image that user selects/took
• Image will be uploaded to the UIImageView in the Table cell 3.2.3 Controller:
• Use custom controller of a UITableViewController 3.3. Solution Implementation:
• 1. Implement Bar Button Item that will take in the image from the camera or photo library
• 2. Add button to add image of your meal from either Camera or photo library
• 3. The user picks either option and takes/chooses a picture and then it will be added to
the first button
• 4. The text field will have a label asking for the user to input what the food in order for
more detail.
• 5. The Save (bar button item) will be able to save both the image and text into file or
photolibrary in order to call it in the Day view
• 6. Test
• 7. Commit

Iteration 3.5 – Completing a help view in order for the user to understand the app 
3.5.1. Problem Formulation:

3.5.1 Scope:
• Add information of the app and guide

3.5.2 Testing Scenarios:
• 1. The button works from main screen and back

3.5.2. Solution Formulation: 

3.5.2.1 Model:
• No changes 3.5.2.2 View:
• Add UILabel to add information 3.5.2.3 Controller:
• No changes, adding new view will create back button with the navigation controller 

3.5.3 Solution Implementation
1. Add HelpViewScreen
2. Add UILabel and input text about information
3. Be able to test and commit

**Iteration Four - Implement saving feature and delete feature as the image is uploaded to tableview**

4.1 Problem Formulation

4.1.1 Scope:
• When you close the app the image of a meal should still be displayed
• When you slide the cell of the image you will be shown the delete button and it will
delete the meal 

4.1.1 Testing Scenarios:
1. Be able to restart the app and see if the meal is still there
2. Be able to delete meal(s) and add more and restart 

4.2 Solution Formulation

4.2.1 Model:
• Save the data into the specific path (foodTracker.data) and be able to call the URL when
loading the images in the table view and saving the images as well as deleting them 

4.2.2 View:
• Add a new file for getting the data source of the images and being able to create functions to save the

4.2.3 Controller:
• MealImagesDataSource to manage and MealImage to encode and decode the stored
variables

4.3 Solution Implementation
1. Add a new custom controller specifically to create the save and delete functions
2. Create the directory connection for a new folder in order to save the images and
text to the specific
3. Create the connection between saving and delete using functions within the controller.
4. Be able to save imported/uploaded images and restart the device
5. Be able to delete by sliding the image/cell in order to delete the meal
6. Test and commit

**Iteration Five - Implement the datePicker on the main screen in order for the user to select day and time and be able to add the date to the meal in order to know when it was eaten.**

5.1 Problem Formulation

5.1.1 Scope:
• Allow the user to choose a date in the form of a day of the week, month and day and then
the time. We assume that the user will be in the year 2018.
• Using the scroll wheel, we allow the user to select the date
• After selecting the date the user will add meals to the specific date and then the date
will appear once the meal image is added 

5.1.2 Testing Scenarios:
• 1. When we select a date and add meals to it and view the day they added the meal
• 2. The user can select multiple different dates and add meals 

5.2 Solution Formulation

5.2.1 Model:
• The DateFormatter() function will be used in order for the app to get date
information.
• Creating a prepare for a segue to allow the information form viewcontroller to send the
date to the MealListViewController will be able to use the lblDate as Date for the
meal name. 

5.2.2 View:
• The main screen (viewcontroller) will use the UIDatePicker, and two UILabels to illustrate the Date and Time respectively.

5.2.3 Controller:
• ViewController and MealListViewController must be edited to add the new
implementations. 

5.3 Solution Implementation
1. Use UIDatePicker and Two UILabels to be placed on the ViewController or main screen.
2. Connect the outlets to the viewcontroller file
3. Using DateFormatter() we will create the functionality and be able to use the scroll feature and update the labels with the respective time the user selected
4. Once a day and time is selected for the meal, the user will be able to click the add meals button
5. In order for the date information to pass on to the table view we will have to use prepare for segue in order for MealListViewController to get the date information from the main page
6. Once an meal is added using the camera feature the name of the meal will be the date it is added.
7. Test and commit