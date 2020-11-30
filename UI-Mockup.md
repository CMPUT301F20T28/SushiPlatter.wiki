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
* [Add/Edit Book](#aed): By clicking the blue dot with the plus sign that is located at the bottom right, it will let the user add a new book. By clicking a book in the current list, it will let the user edit the information of the selected book. Both actions will jump to [Add/Edit Book](#aed).
* Delete: Long press on an item, and then click "OK" in the pop-up window to delete a book. Click "Cancel" to cancel this operation.
* Book information: Each book contains a photo, name, description, status(Borrowed; Available; Accepted; Requested), and the name of the borrower. Users can accept or deny the book request from others. The status of those books that have accepted borrowing request will show as "Accepted", and for those that have confirmed borrowed will show as "Borrowed". Otherwise, the status is "Available". 
* Search box: let use search books with keywords.
* [Filter](#filter): icon with 3 parallel lines icon that locates at the most right. It fetches owned books with selected book status.
* [Message Notification](#message): envelope button locates in between the filter and the search box. It notifies the user if there is any feedback or decision of the borrowing.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/13.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/3.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/18.png" width="30%" height="30%" /<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/17.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/12.png" width="30%" height="30%" />


<a id="aed">Add/Edit Book</a>
-------------------
Lets user update information about the book.
* Image: User can upload a photo of the book as well as removing.
* Description: hand type or scanning the ISBN code to get descriptions in text.
* Status: Show the current status of the book (default is "Available").
* Ok Button: confirm an update.
* Back Button: cancel edition and return back to the previous page.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/11.png" width="30%" height="30%" />


<a id="share">Share Library</a>
-------------------
In Share selection, it shows all the available books.
* Book information: Each sharable book has a photo, book name, description, and the username of the owner. Book status is always available in the share library.<br/>
* Send a borrow request: Click on the book can [Sent Request to Borrow](#sentr) to the owner.
* By clicking the username, the user can view the profile of the owner. 
* Search box: let use search books with keywords.
* [Message Notification](#message): envelope button locates on the right side. It notifies the user if there is any feedback or decision of the borrowing.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/4.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/16.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/12.png" width="30%" height="30%" />


<a id="sentr">Sent Request to Borrow</a>
-------------------
This page shows the send request page.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/11.png" width="30%" height="30%" />
 

<a id="borrowed">Borrowed Books</a>
-------------------
In borrowed selection, it shows all books the user borrowed and has sent a request on
* Book information: Each book has a photo, username, description, owner's name, and status(Request, Accepted, Borrowed).
* The user can view the profile of the owner by clicking the username of the user. 
* If the Book status becomes "Request". The user can click view [Map](#map) and see the location for trading. Click the [Scan](#scan) to scan the ISBN code for borrowing confirmation. Same process for returning the book.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/15.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/31.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/32.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/33.png" width="30%" height="30%" />


<a id="request">Book Requests</a>
-------------------
In borrowed selection, it shows all books the user borrowed and has sent a request on
* Book information: Each book has a photo, username, description, owner's name, and status(Request, Accepted, Borrowed).
* The user can view the profile of the owner by clicking the username of the user. 
* If the Book status becomes "Request". The user can click view [Map](#map) and see the location for trading. Click the [Scan](#scan) to scan the ISBN code for borrowing confirmation. Same process for returning the book.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/15.png" width="30%" height="30%" />


<a id="sender">View Request Sender</a>
------------------
View all borrowing request senders and their profiles. As well as accepting a request and deny requests


<a id="message">Message Notification</a>
-------------------
It notifies the user if there is any feedback or decision of the borrowing.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/6.png" width="30%" height="30%" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/24.png" width="30%" height="30%" />
  

<a id="scan">Scan</a>
-------------------
This page is responsible for ISBN scanning.
   
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/33.png" width="30%" height="30%" />
  


<a id="map">Map</a>
-------------------
This page shows the location of the owner from whom the user wants to borrow books.

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Part4_ui/32.png" width="30%" height="30%" />
 