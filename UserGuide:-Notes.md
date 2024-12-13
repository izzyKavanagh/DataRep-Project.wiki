# Notes Page
### 1-Purpose of the page
The Notes page's purpose is to display the user's notes as well as allow the user to create, edit and delete notes. The user may also search notes by title

### 2-Page Structure
The 'Notes' page is structured as follows:
* Cards displayed in rows so user can see previews of all their created notes
* Each card displays preview of user's note, as well as the note's title, date of creation, and date of last edit
* Search bar to search notes
* Button to create new note
* Modal for viewing full note: 
> * Edit Button 
> * Close Button
> * Delete Button
* Modal for confirming deletion:
> * Close button
> * Delete Button
* Navigation Bar with links to all four pages

### 3-Functionality
* Card displaying preview of notes is clickable and opens a modal with full view of note and buttons for close, edit, delete
* Card displaying preview of notes also displays date created (unchangeable by user) and date edit (updated when note is edited)
* Card and Modal displaying note preserves html formatting of note - displays styled text
* Modal Displaying full note:
> * Close Button: closes modal
> * Edit Button: links to Edit Notes Page (see UserGuide: Edit Notes Page for more information)
> * Delete Button: opens the 'Confirm deletion modal'
* Modal for confirming deletion: 
> * Close Button: closes modal
> * Delete Button: deletes note and closes 'Confirm Deletion' Modal and 'Full Note' Modal
* Create Note Button: links to Create Note page (see UserGuide: Create Notes Page for more information)
* Search Bar: prompts user to search their notes - Notes are searched by title and dynamically sorted and displayed when user types into search bar
* Navigation Bar: links to all four pages of the app and persists throughout use of app

## Notes Page
![Screenshot_13-12-2024_44912_localhost](https://github.com/user-attachments/assets/2b2f4ce9-d068-4658-b8b5-3fe746c5dcaf)

## Notes Page Modals
### Full Note View
![Screenshot_13-12-2024_51137_localhost](https://github.com/user-attachments/assets/0571c5b1-c3bd-47c3-95fe-282b1e6fb1e9)

### Confirm Deletion
![Screenshot_13-12-2024_51226_localhost](https://github.com/user-attachments/assets/ce70c419-acf6-4f94-87c4-f17fcb236c3a)
