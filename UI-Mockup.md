# UI Mockup

<a id="login">User Login Activity</a>:
-------------------
Allow users login their account when they first time download the app or finish the register. The switch can show or encrypt the password user enter in. The login button allow the user to enter the [Main Page](#main) of the app. The Sign Up button will jump to the [Register Activity](#sign).

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Main_Page.png" width="400" height="700" />


<a id="sign">User Sign Up Activity:</a>
-------------------
Allow users to sign up with their personal information, unique Username and password. The program will auto generate a personal profile through the person information. The switch can show or encrypt the password user enter in. Press the Login button will jump back to [Login Activity](#login).  

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Register_Activity.png" width="400" height="700"  />
 
<a id ="main">Main page:</a>
-------------------
This Main page contain Bottom Navigation View and have three items: [Mybooks fragment](#mybook), [Share fragment](#share) and [Borrowed fragment](#borrowed). It also contain a Navigation View which shows the user name, user photo and some instant function. Press on the user photo will jump to the [Personal Profile](#pfile).  
  
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Mybooks.png" width="400" height="700" />   <img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Navigation_View.png" width="400" height="700" />
   

<a id="mybook">MyBook fragment</a>
-------------------
In the Mybook selection, user’s status is the owner, user can add/edit the books they own through the add button in the right-down corner/press the item in the list view, by dong this will jump to the [Add/Edit Book Activity](#aed) to add/edit the information and attach the image of the book that the user want to add/selected. User could also delete a book by long click on a item, and press the ok button on the dialog fragment come out. User could accept or deny the requirements of others on his book by clicking the status R(which means there is a requirement) to see the borrower’s detail, if accept the request the book status will become AC if not back to AV. If the Book status become accept, user could click on the book status to [scan](#scan) the ISBN code to confirm that the book has been borrowed by the borrower face to face after owner and borrow scan the ISBN code the Book status become Borrowed, when returning is the same. User could use the searching bar above to search the book with the key word enter in or use the filter in the right corner of the tool bar with the specific status that the book have. Each book (item) in the list view contains book image (if no image attach it will use default image as shown), Book name, Book description, Book status(B: Borrowed, AC: Accepted, R: Required, AV: Available ) and the Borrower’s name. The message button between filter and search bar will notify the user if their book have a request or the user’s request have been accepted or denied.  

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Add:Edit_Book_Activity.png" width="400" height="700" />  <img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/SentRequest_Activity.png" width="400" height="700" />    
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image007.png" width="400" height="700" />  <img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image008.png" width="400" height="700" />

<a id="share">Share fragment:</a>
-------------------
In the Share selection, shows the all the book that all the users upload and the status is available, users can search for the book they want by entering the key word in the search bar above or use the filter in the right corner of the tool bar with the specific category that the book in. Each book (item) in the list view contains book image, Book name, Book description, Book status(always avaliable) and the owner’s name. Click on the item could go to the [sentRequest Activity](#sentr) to sent a book request to the owner. The message button between filter and search bar will notify the user if their book have a request or the user’s request have been accepted or denied.   

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Share_fragment.png" width="400" height="700" />  <img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image010.png" width="400" height="700" />    
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image011.png" width="400" height="700" />  <img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image012.png" width="400" height="700" />
     
<a id="borrowed">Borrowed fragment:</a>
-------------------
In borrowed selection, user’s status is borrower. For each book the user sent request (which means the user is not the book owner, and get it by borrow from other) will come to the Borrowed. Each book (item) in the list view contains book image, Book name, Book description, Book status(P: Pending(the book owner is deciding), T: Trade(The book owner accept the request), D: Deny(The book owner deny the request), B: Borrowed(have already borrowed)) and the owner’s name. And if the Book status become Trade you can click on the trade status jump to [map Activity](#map) and see where could borrow the book in map, or click the trade item jump to the [Scan Activity](#scan) to scan the ISBN code to confirm that you have already get the book face to face from the owner, after both owner and borrower scan the ISBN code the trade status become Borrowed. Also when returning is the same.  

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Borrowed_fragment.png" width="400" height="700" />
 

<a id="pfile">Personal Profile:</a>
-------------------
This page shows the personal profile that contains the information user register, and by click the edit profile user could edit the profile of his or her own.   

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/Personal_Profile.png" width="400" height="700" />
 
<a id="aed">Add/Edit Book Activity:</a>
-------------------
In this page you could edit or add the book information and can use the photo button to use picture to text function, to get the description from the book.    

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image015.png" width="400" height="700" />
  
<a id="scan">Scan Activity:</a>
-------------------
This page shows the ISBN scanning process. 
   
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/scan_Activity.png" width="400" height="700" />
<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image017.png" width="400" height="700" />
  
<a id="sentr">Sent Request Activity:</a>
-------------------
This acitivity show the sent request page

<img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image018.png" width="400" height="700" />

<a id="map">Map Activity:</a>
-------------------
This activity shows the location of the owner that the user want to borrow book from

 <img src="https://github.com/CMPUT301F20T28/SushiPlatter/blob/main/doc/UI_images/image019.png" width="400" height="700" />