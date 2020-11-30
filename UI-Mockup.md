# UI Mockup
*Welcome to the mockup page* 😺<br/>
## Navigation🔍
* [Login](#login)
* [Sign-up](#sign)
* [Main Page](#main)
  * [Message Notification](#message)
  * [Personal Profile](#pfile)
  * [Mybooks](#mybooks)
    * [Filter](#filter)
    * [Add/Edit Book](#aed)
  * [Share Library](#share)
    * [Sent Request to Borrow](#sentr)
  * [Borrowed Books](#borrowed)
    * [Scan](#scan)
    * [Map](#map)
  * [Book Requests](#request)
    * [View Request Sender](#sender)
    * [Scan](#scan)
    * [Map](#map)

***


<a id="login">User Login Activity</a>
-------------------
Allow users to log in to their accounts when they first download the app or after the registration finished. The switch can display or encrypt the password entered by the user. The login button brings the user to the [Main Page](#main) of the app. The Sign-Up button jumps to the [Register Activity](#sign).

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/1.png" width="30%" height="30%" />


<a id="sign">User Sign Up Activity</a>
-------------------
Users need to sign up with their personal information such as a unique username and password. The app will auto-generate a personal profile through personal information. The switch can display or encrypt the password entered by the user. The login button brings the user back to [Login Activity](#login).  

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/2.png" width="30%" height="30%" />


***
<a id ="main">Main Page</a>
-------------------
The bottom of the main page contains a horizontal navigation bar that has 4items: [Mybooks](#mybook), [Share Library](#share), [Borrowed Books](#borrowed) and [Book Requests](#request). Swipe to the right from the left edge of the screen to display the vertical navigation bar. This vertical navigation bar shows the username, profile photo and some instant functions. Clicking profile photo will jump to the [Personal Profile](#pfile). Clicking the item will go to its corresponding functional page.
  
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Mybooks.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/8.png" width="30%" height="30%" />


<a id="pfile">Personal Profile</a>
-------------------
This page displays personal information, which contains information such as name, email, and phone number. By clicking Edit Profile, it will let the user update the personal information.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/9.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/10.png" width="30%" height="30%" />


<a id="mybooks">MyBooks</a>
-------------------
In MyBooks selection, all displayed books are owned by the current user.
* Add / Edit a book: By clicking the blue dot with the plus sign that is located at the bottom right, it will let the user add a new book. By clicking a book in the current list, it will let the user edit the information of the selected book. Both actions will jump to [Add/Edit Book](#aed).
* Delete: Long press on an item, and then click "OK" in the pop-up window to delete a book. Click "Cancel" to cancel this operation.
* Book information: Each book contains a photo, name, description, status(Borrowed; Available; Accepted; Requested), and the name of the borrower. Users can accept or deny the book request from others. The status of those books that have accepted borrowing request will show as "Accepted", and for those that have confirmed borrowed will show as "Borrowed". Otherwise, the status is "Available". 

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/3.png" width="30%" height="30%" />

* Search box: let use search books with keywords.
* Filter: icon with 3 parallel lines icon that locates at the most right. It fetches owned books with selected book status.
* Message notification center: envelope button locates in between the filter and the search box. It notifies the user if there is any feedback or decision of the borrowing.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/3.png" width="30%" height="30%" />


<a id="share">Share Library</a>
-------------------
In Share selection, it shows all the available books upload by all users. The users can search for the book they want by with keywords or use the filter.
* Book information: Each book in the list contains an image, name, description, status(B: Borrowed; AC: Accepted; R: Required; AV: Available), and the name of the owner. <br/>
* Send a borrow request: Click on the book can go to the [Sent Request Activity](#sentr) to send a book borrowing request to the owner.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Share_fragment.png" width="30%" height="30%" /> 

* Search bar: A search field that allows users to search books with keywords.
* Notification: A message button that locates at the right of the search bar. It notifies the user if there is a borrowing request or the feedback decision of the request.
* Filter: A 3 parallel horizontal lines icon that that locates at the right of the Notification. It shows books that matched a specific status.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part3_ui/sharebook_view.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part3_ui/sharebook_filter.png" width="30%" height="30%" />
 

<a id="borrowed">Borrowed Fragment</a>
-------------------
In borrowed selection, the user's status is the borrower. For each book, the user(not the owner) sends a request to the owner.
* Book information: Each book in the list contains an image, name, description, status(Pending, owner is deciding; Trade, owner accepted the request; Deny, owner denied the request; Borrowed, have already borrowed), and the name of the owner.
* If the Book status becomes "Trade". The user can click on the trade status to jump to [Map Activity](#map) and see the location for trading in the map or click the trade item to jump to the [Scan Activity](#scan) to scan the ISBN code for trading confirmation. Same process for returning the book.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part3_ui/borrowed_view.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part3_ui/borrowed_filter.png" width="30%" height="30%" />


<a id="aed">Add/Edit Book Activity</a>
-------------------
This page is responsible for adding a book and editing the information. The app allows users to save information about the book, such as book name, author name, ISBN code, and the description of the book. 
* Image: User can upload a photo of the book.
* Description field: By clicking the camera in the box, the user can scan the ISBN code to get text descriptions automatically.
* Status: Show the current status of the book (default is "Available").
* Ok Button: confirm update to the new data.
* Back Button: Cancel edition and return back to the main page.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part3_ui/add_edit.png" width="30%" height="30%" />
  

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