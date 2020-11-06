# UI Mockup -- part 2
*Welcome to the mockup page* 😺<br/>
## Navigation🔍
* [Login](#login)
* [Sign-up](#sign)
* [Main Page](#main)
  * [Personal Profile](#pfile)
  * [Mybooks](#mybook)
    * [Add/Edit Book Activity](#aed)
  * [Share](#share)
    * [Sent Request Activity](#sentr)
  * [Borrowed](#borrowed)
    * [Map Activity](#map)

***


<a id="login">User Login Activity</a>
-------------------
Allow users to log in to their accounts when they first download the app or after the registration finished. The switch can display or encrypt the password entered by the user. The login button brings the user to the [Main Page](#main) of the app. The Sign-Up button jumps to the [Register Activity](#sign).

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Main_Page.png" width="30%" height="30%" />


<a id="sign">User Sign Up Activity</a>
-------------------
Users need to sign up with their personal information such as a unique username and password. The app will auto-generate a personal profile through personal information. The switch can display or encrypt the password entered by the user. The login button brings the user back to [Login Activity](#login).  

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Register_Activity.png" width="30%" height="30%" />


***
<a id ="main">Main Page</a>
-------------------
The bottom of the main page contains a horizontal navigation bar that has three items: [Mybooks fragment](#mybook), [Share Fragment](#share) and [Borrowed fragment](#borrowed). Swipe to the right from the left edge of the screen to display the vertical guide. This vertical navigation bar shows the username, profile photo and some instant function. Clicking profile photo will jump to the [Personal Profile](#pfile).  
  
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Mybooks.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Navigation_View.png" width="30%" height="30%" />


<a id="pfile">Personal Profile</a>
-------------------
This page displays personal information, which contains information such as name, email, and phone number. By clicking "Edit Profile", users can update their personal information and profile photo.  

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Personal_Profile.png" width="30%" height="30%" />


<a id="mybook">MyBook Fragment</a>
-------------------
In My Books selection, the user's status is the owner of the book.
* Add/Edit: By clicking the blue dot with the plus sign that is located at the bottom right, it will let the user add a new book. By clicking the blue dot with a plus sign in the lower right corner, the user can add a new book. By clicking an item in the current book list, and then clicking the same blue dot, the user will be allowed to edit the information of the selected book. Both actions will jump to [Add/Edit Book Activity](#aed).
* Delete: Long press on an item, and then click "OK" in the pop-up window to delete a book. Click "Cancel" to cancel this operation.
* Book information: Each book in the list contains an image (displayed default image as shown if no attached), name, description, status(B: Borrowed; AC: Accepted; R: Required; AV: Available), and the name of the borrower. Users can accept or deny the book request from others. By clicking the status R, the book owner can view the details of the borrower. After accepting the request, the status of the book will change to "AC", otherwise, the status will change back to "AV". The owner needs to click the status icon to [Scan](#scan) the ISBN code to confirm whether the book has been borrowed. The borrower needs to face the owner in order to scan the ISBN code for borrowing. Same process for returning the book.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/AddEdit.png" width="30%" height="30%" /> 

* Search bar: A search field that allows users to search books with keywords.
* Notification: A message button that locates at the right of the search bar. It notifies the user if there is a borrowing request or the feedback decision of the request.
* Filter: A 3 parallel horizontal lines icon that that locates at the right of the Notification. It shows books that matched a specific status.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image008.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/SentRequest_Activity.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image007.png" width="30%" height="30%" />


<a id="share">Share Fragment</a>
-------------------
In Share selection, it shows all the available books upload by all users. The users can search for the book they want by with keywords or use the filter.
* Book information: Each book in the list contains an image, name, description, status(B: Borrowed; AC: Accepted; R: Required; AV: Available), and the name of the owner. <br/>
* Send a borrow request: Click on the book can go to the [Sent Request Activity](#sentr) to send a book borrowing request to the owner.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Share_fragment.png" width="30%" height="30%" /> 

* Search bar: A search field that allows users to search books with keywords.
* Notification: A message button that locates at the right of the search bar. It notifies the user if there is a borrowing request or the feedback decision of the request.
* Filter: A 3 parallel horizontal lines icon that that locates at the right of the Notification. It shows books that matched a specific status.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image012.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image011.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image010.png" width="30%" height="30%" />
 

<a id="borrowed">Borrowed Fragment</a>
-------------------
In borrowed selection, the user's status is the borrower. For each book, the user(not the owner) sends a request to the owner.
* Book information: Each book in the list contains an image, name, description, status(P: Pending, owner is deciding; T: Trade, owner accepted the request; D: Deny, owner denied the request; B: Borrowed, have already borrowed), and the name of the owner.
* If the Book status becomes "Trade". The user can click on the trade status to jump to [Map Activity](#map) and see the location for trading in the map or click the trade item to jump to the [Scan Activity](#scan) to scan the ISBN code for trading confirmation. Same process for returning the book.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Borrowed_fragment.png" width="30%" height="30%" />
 

<a id="aed">Add/Edit Book Activity</a>
-------------------
This page is responsible for adding a book and editing the information. The app allows users to save information about the book, such as book name, author name, ISBN code, and the description of the book. 
* Image: User can upload a photo of the book.
* Description field: By clicking the camera in the box, the user can scan the ISBN code to get text descriptions automatically.
* Status Button: prompts user to pick status for the book, and show the current status.
* Ok Button: confirm update to the new data.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/add_edit_new%20.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/add_edit_book_status_popup.png" width="30%" height="30%" />
  
<a id="sentr">Sent Request Activity</a>
-------------------
This page shows the send request page.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image018.png" width="30%" height="30%" />


<a id="scan">Scan Activity</a>
-------------------
This page is responsible for ISBN scanning.
   
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/scan_Activity.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image017.png" width="30%" height="30%" />


<a id="map">Map Activity</a>
-------------------
This page shows the location of the owner from whom the user wants to borrow books.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image019.png" width="30%" height="30%" />