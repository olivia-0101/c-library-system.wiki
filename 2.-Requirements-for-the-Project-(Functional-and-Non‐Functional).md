**PROJECT REQUIREMENTS**

_Functional Requirements:_

* The system shall allow users to log in securely.
* The system shall allow users to check which books they have borrowed.
* The system shall allow users to view available books.
* The system shallow allow users to search for books by title or by author.
* The system shall allow a library member to borrow a library book.
* The system shall only permit library members to borrow up to five books at once, and no more.
* The system shall allow librarians to add, remove and update book information.
* The system shall allow librarians to manage book requests.
* The system shall allow librarians to generate reports in regards to overdue books.
* The system shall update the status of a book when it is borrowed or returned.
* The system shall display basic user information depending on the user.
* The system shall send alerts to users relating to various functions of the library.

_Non-Functional Requirements:_

* The system shall respond to user actions immediately.
* The system shall be implemented using object oriented programming principles.
* The system shall ensure only five books at most are borrowed at once by a user.
* The system shall cause book reservations to expire automatically after three days if not collected.
* The system shall be suitable for classroom demonstration.


***


**CLASS DIAGRAM FOR THE SYSTEM**

<img width="2022" height="1020" alt="image" src="https://github.com/user-attachments/assets/152af093-c9b6-400c-8884-2fdd83f05504" />


***

****PSEUDOCODE FOR THE SYSTEM****


**_1) Setting Up The System_**

START LibrarySystem

create LibrarySystem

load Users*

load Books*

run findUser

run findBook

display login screen

END



**_2) Login Process_**

FUNCTION logIn

input userID

user = LibrarySystem.findUser(userID)

if userID not found display "User cannot be found"

ELSE IF user ID exists call input password

IF password correct

allow access

ELSE display "Password incorrect"

END FUNCTION


**_3) Menu Setup_**

WHILE user logged in

display main menu

IF user is LibraryMember then

display borrowedBooks

run borrowBooks

run returnBooks

run reserveBook

IF user is Librarian

run addBook

run updateBook

run removeBook

run generateReport

END


**_4) Borrowing Books (Library Member)_**

FUNCTION borrowBook

input title

book = LibrarySystem.findBook(title)

IF book not found

display "requested book cannot be found"

IF book status is borrowed

display "requested book is unavailable"

IF maximum borrowing limit is reached

display "cannot borrow more than five books at a time"

ELSE

member.borrowBook(book)

book.beBorrowed

update BookStatus

display "Book borrowed successfully"

update books: vector<Book*>

END


**_5) Overdue Reports (Librarian)_**

FUNCTION generateReport

for all books in borrowedBooks

if today == book.dueDate

function sendAlert

END


**_6) Penalties (Administrator)_**

FUNCTION issuePenalty

for all books in member's borrowedBooks

if today > book.dueDate

display  "This book has expired. You have received a penalty"


**_7) Returning Books (Library Member)_**

FUNCTION returnBook

remove book from LibraryMember's borrowedBooks list

book.beReturned

clear dueDate

update BookStatus

display "This book [title] has been returned to the library"

END


**_8) Adding a Book to the System (Librarian)_**

FUNCTION addBook

add book to vector