### 1-Purpose of the page
The Grade Calculator page's purpose is to allow a user to calculate a grade's total contribution to a module. The page also allows the user to save calculation results which are then displayed on the page.

### 2-Page Structure
The 'Grade Calculator' page is structured as follows:

* Card containing grade calculator
* Form with Input fields for module, title, grade, and weighting
* Save results button 
* Saved Grades Container to display cards displaying saved calculations with the following information: module, title, grade, weighting, and result (contribution to module total)
* Edit Button 
* Modal for editing saved calculations:
> * Save Button
> * Cancel Button
* Delete Button
* Navigation Bar with links to all four pages

### 3-Functionality

* Input fields of calculator have constraints: 
> * Module : mandatory
> * Title: none
> * Grade & Weighting: number
* Save button: clears the calculator's input fields and saves & calculates the result (contribution to module total) and displays calculation information in a new card at the bottom of the 'Saved Grades' container
* Edit Button: opens edit modal
* Edit Modal: allows user to edit existing calculation information through input boxes (prefilled with existing information) 
> * Cancel Button: aborts the 'edit calculation information' process 
> * Save Button: saves the new calculation information and recalculates the result (contribution to module total) if needed
* Delete Button: deletes card containing calculation information from the 'Saved Grades' container
* Saved Grades container displays all saved calculation information sorted from oldest to newest
* Navigation Bar: links to all four pages of the app and persists throughout use of app

## Grade Calculator Page
![Screenshot_13-12-2024_45339_localhost](https://github.com/user-attachments/assets/7f9bc3b4-1162-4687-8896-220405b30fb7)

## Edit Modal
![Screenshot_13-12-2024_6225_localhost](https://github.com/user-attachments/assets/c5a17878-a420-44ea-a8e2-cc72d1d484d0)
