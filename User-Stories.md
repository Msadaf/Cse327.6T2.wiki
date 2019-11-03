# 4.Add Card and Credentials Info

---
 ### As a User 
### I want to add Card and Credentials Info
###  for future Use Of this service   

                          
                 
***
 
 **Confirmation:**
1.	Can add cards and credentials - through submitting titles, categories, related QR / Barcode / Special Code, expire date, Descriptions and then pressing “add” button.
2.	Not logged in/signed up- cannot Add Card and Credentials Info and redirected them to the log in or sign up page.

3.	Before adding process- ask access to the camera, messaging and storage feature of their devices.
4.	For missing fields and invalid info- display error messages. 
5.	  After Submissions – show password protection options to secure their uses.
6.	  After Submissions- show edit button.
7.	Done adding items-   viewed all cards and credentials according to categories.
8.	Log out done- Save all the data under that user.  
9.	After adding cards and credentials-  show push notifications if the user got any privilege regarding them.
 
**10.Success:**  
valid information and refer to Home Page.
a.	“Added Successfully” – store all details in database

**11.Failure: **
display message - “”
a. Incorrect Card/Credentials Number
b. Invalid QR/Barcode/Digits
c. Expired Already
d. Already Added
e. Data not found
f. Server failed, try again later.


# 5.View Card and Credentials Info

---
### As a User 
### I want to add Card and Credentials Info
### for future Use Of this service
***

**Confirmation:**
1.	Can View cards and credentials info - such as titles, categories, related QR / Barcode / Special Code, expire date, Descriptions.

2.	Not logged in-  display “To view you need to log in first. Click to Log in”.

3.	User want to View QR / Barcode / Special Code – Show the encrypted version for user protection.

4.	View all cards and credentials - under categories and displayed only by titles.

5.	To view other details- click on the titles.

6.	If users delete cards and credentials info – don’t display anything regarding that

7.	If the admin puts restrictions on view items – Can’t be viewed by users

8.	   password protection for items – restrict view.
9.	View password protected items - submit password first

10.	  Put wrong password 5 times- block view and display message “forgotten password” and repeat authentication procedure for protection.

11.	 add inadequate or invalid info- can’t view items or use them in future.


12.	 Server failure -users can’t view items instead a message will be displayed.


**13.Success:  **
    Display all stored details.

**14.Failure: **
display message  -“ ”
a.	Nothing added to show
b.	Log in to View items
c.	Add to view items
d.	Service Failure, Try again later.

 ---
### As a Admin User
### I want to View Card and Credentials Info that my clients are using 
### So that I can monitor and provide facilities To my clients
***

1.	Can view Card and Credentials Info -that the clients of that services are using.
2.	Can monitor- the usage, share or not usage of the services of  the viewed items their clients.
3.	Can Block-the the view cards and credentials to restrict use or share.



# 7.Share Credentials

---
### As a User
### I want to Share Credentials with my acquaintances
### If I don’t want to use them in future

***

**Confirmation:**
1.	To share cards and credentials – put phone numbers of the regarding user and share coupon, tickets etc. service.
2.	Block share for  Bank Cards, Id Cards, Driver License .
3.	User for share is not registered – display message “User needs to sign up first” ,,select ok and display “share the app link through SMS to the user” 
   Select ‘ok’: open message dialogue and share.
   Select ‘cancel’: return to previous page.
4.	Not logged in- “Need to log in first”,,, select ok and redirect to login page
5.	If server fails- display message ‘can’t share server failed. Try again later”.
6.	If admin restricts to share – display “Contact admin to share”
7.	Not added any items- display “Nothing added to share”
8.	Expired dates- “Expired to share”
9.	Logged in when the shared item expires and still clicked – display “Can’t show, already expired”
10.	Unknown contacts- show Block options.
11.	Blocked contacts- can’t share anything with the user who blocked them.

**12.Success:  **
valid information and refer to View Page.
a. “Shared Successfully” – retrieve data from previous user ,block it for them and pass it to the new user.

**13.Failure: **
display message -“ ”
a. Cannot share this catagory.
b. Expired
c. User do not exists
d. Couldn’t find the user.
d. Service Failure, Try again later.
               


 












