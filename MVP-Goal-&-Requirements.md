### Goal
Develop the library management system's website UI and admin functionality, 
inspired by existing https://jurmala.biblioteka.lv/AlisePAC LMS.

### MVP Requirements
**As a visitor, I should be able to:**
- search books by title or author without the need to authenticate
- view all book actions like order or join the queue, but the action will require authentication
- log into a system with credentials provided by a librarian

**As a member(user) I should be able to:**
- do everything that visitor can
- order a book, which is on a shelf at the moment
- View current reservations
- put myself in a queue in case the book is already reserved

As a member I **should not be able** to log into an admin area

**As an admin librarian:**
- manage all members
- manage all books and related entities such as Authors or Publishers

**A staff librarian should be able to:**
- process book orders.
- process book reservations