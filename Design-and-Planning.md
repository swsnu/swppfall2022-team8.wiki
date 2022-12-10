## Revision History
* Rev. 1.0 2022-10-24 - initial version 
* Rev. 1.1 2022-11-08 - revised
* Rev. 1.2 2022-12-10 - revised

## System Architecture
![system architecture](https://user-images.githubusercontent.com/107753635/206851667-115a0fed-18d6-46b7-8c65-bd600f9550e6.png)


* Frontend
   * React.js: frontend library
   * Redux: state management
   * Nginx
* Backend
   * Django
   * Celery
   * Redis
   * S3
   * RDS (MySQL)
   * uWSGI
   * Daphne

## Backend
### Model ER-Diagram

This is the structure of Django model we will use.

![E-R diagram drawio](https://user-images.githubusercontent.com/61928634/200846128-9f5d66d1-502d-4ff4-a19a-80a935b2fb73.png)


Rectangle stands for relation schema. The attributes are listed inside relation rectangle, followed by methods for Django models. "PK" indicates primary key, "FK" indicates foreign key and the arrow represents the constraints for foreign keys.

### Backend API

**Model** | **API** | **GET** | **POST** | **PUT** | **DELETE**
-- | -- | -- | -- | -- | --
Book | /api/book/ | Get book info at most 1000 queriable by title, author, and tag | Create new book | X | X
  | /api/book/:id/ | Get specified book info | X | Edit book info | Delete book
(LendInfo) | /api/lend/ | Get lend info and book info queriable by title, author, and tag | Create register | X | X
 &nbsp; | /api/lend/:id/ | Get specified lend info | X | Edit lend info | Delete lend info
 &nbsp; | /api/lend/user/ | Get lend info specified user lended | X | X | X
(BorrowInfo) | /api/borrow/ | X | Create new borrow | X | X
 &nbsp; | /api/borrow/:id/ | X | X | Edit borrow state | X
 &nbsp; | /api/borrow/user/ | Get borrow info specified user lended | X | X | X
User | /api/user/ | X | Create new user | X | X
 &nbsp; | /api/user/login/ | X | Sign in | X | X
 &nbsp; | /api/user/logout/ | X | X | Sign out | X
 &nbsp; | /api/user/watch/ | Get users watching lends | X | Edit watching lends | X
 &nbsp; | /api/user/tag/ | Get user's subscribed tags | X | Edit user's subscribed tags | X
 &nbsp; | /api/user/recommend/ | Get recommendation based on user's subscribed tags | X | X | X
 Chat | /api/room/ | Get the chat room | Create a new chat room | X | X

## Frontend

### View

This is the user interface for view design.

![view의 복사본 drawio (1)](https://user-images.githubusercontent.com/61928634/197336605-1342e094-6c27-4a86-983b-8692f1280fe0.png)

The functionality and the requirement for each page are described as follow. 

1. Main Page

- Search bar for searching books. It navigates to List Page. 
- Show book recommendation.
- Logo, Chatting, User Status and Register button should be in the top of the all pages.

2. Book Detail Page

- Show book information(image, owner, book name, book status, borrowing cost, book status, book description)
- Request button should navigate to Book Request Page.
- Watch button makes the user get the status of book whenever it is available. 
- Edit button is visible only for the owner. It navigates to Book Edit Page. 

3. Book Request Page

- It shows questions the owner already prepared. 
- The user can write the answer for the questions in the answer input.
- Send to lender navigates to Chatting Page and sends the answers to the book owner.

4. Book Register Page

- Book Register Page can be available by clicking Register button in the top of any page.
- User can upload book image and write book information(name, borrowing cost, info, tag, questions)
- Add question button makes new question input which the user can prepare a new question.
- Submit button navigates to Book Detail Page which the user submitted. 

5. List Page

- The page shows the search result. 
- Each book detail should show book image, book name, book description.
- Search bar must be shown in this page too.

6. Book Edit Page

- Book Edit Page is similar to Book Register Page except the input should be already filled with existing information.

7. User Status Page

- It shows lists of books which user lent, borrowed, is watching.
- Each book list should show the book image, book name, book description.

8. Chatting Page

- It should show the list of other users the user chatted before.
- Clicking other user, the chatting must be shown.
- User can write messages in the input. 
- Clicking Submit button, the messages sends to the other user.
- The user chatting works in real time.

### Frontend Components
![image](https://user-images.githubusercontent.com/61928634/201462757-f87b4525-2e6f-4b94-a2f9-51e5f6bc0011.png)

## Implementation Plan
![sprint](https://user-images.githubusercontent.com/61928634/197341321-dcbd666d-4bda-4460-99df-3efffed35367.png)

### Sprint Plan

Front(Page) | Back | Feature | Difficulties(1-5) | Expected Time(mins) | Sprints | Person
-- | -- | -- | -- | -- | -- | --
Main |   | go to BookList page | 1 | 5 | 2 | 준수
BookList |   | go to BookList page | 1 | 5 | 2 | 대현
  |   | go to BookDetail page | 1 | 5 | 2 | 대현
  |   | go to Main page | 1 | 5 | 2 | 대현
  |   | go to Chat page | 1 | 5 | 2 | 준수
  |   | go to BookRegister page | 1 | 5 | 2 | 준수
BookRegister |   | input blanks, can add and delete tags and additional questions | 1 | 10 | 2 | 준수
BookEdit |   | input blanks, can add and delete tags and additional questions | 1 | 5 | 2 | 대현
BookDetail |   | show detailed info | 1 | 5 | 2 | 대현
  |   | go to BookRequest page | 1 | 5 | 2 | 태영
  |   | go to BookEdit page | 1 | 5 | 2 | 태영
BookRequest |   | show additional questions, input blanks | 1 | 5 | 2 | 태영
  |   | go to Chatting page | 1 | 5 | 2 | 태영
  | Book Model |   | 3 | 30 | 2 | 환호
All Pages  (when signed in) |   | can go to Main page, Chatting page, UserInfo page, Book Register page | 1 | 150 | 3 | 준수, 대현
All Pages  (when signed in) |   | can logout | 2 | 5 | 1 | 대현
Signup |   | create user, go to Main page | 2 | 20 | 3 | 대현
Sign in |   | login, go to Main page | 2 | 20 | 3 | 대현
UserInfo |   | show current books lending,  can go to book detail page | 2 | 20 | 3 | 준수
  |   | show current books borrowing, can go to book detail page | 2 | 20 | 3 | 준수
  |   | show and can change preference tags | 2 | 20 | 3 | 준수
  |   | show watching books' status  and can cancel watching | 2 | 20 | 3 | 준수
Chatting |   | can select chatting room by clicking user | 2 | 20 | 3 | 대현
  |   | can send and receive message | 5 | 360 | 3 | 대현
Main |   | show recommended books and can go to book detail | 4 | 240 | 3 | 준수, 환호
BookDetail |   | can watch book status | 2 | 20 | 3 | 준수
BookRequest |   | can go to Chatting page, automatically send first message with answers of additional questions | 2 | 20 | 3 | 태영
BookList |   | can search by author, title, tag | 3 | 60 | 3 | 대현
  | recommendation system | basic recommendation system | 2 | 20 | 3 | 준수
  | combine frontend and backend | ensure every pages work correctly | 2 | 20 | 3 | 대현
  | recommendation system | advanced recommend with ML | 5 | 360 | 4 | 준수
BookRegister |   | upload book image | 3 | 60 | 4 | 준수
BookEdit |   | upload book image | 2 | 20 | 4 | 준수
BookDetail |   | show book image | 2 | 20 | 4 | 대현
Main |   | watching book notification  when book is able to borrow | 3 | 60 | 4 | 대현
BookDetail |   | lender can change book status to returned | 3 | 60 | 4 | 대현
BookRegister |   | book title can be selected among  search results of current keyword | 4 | 240 | 4 | 준수
Testing All pages | Test |   | 4 | 240 | 4 | 대현, 환호
Design all pages |   | design with CSS | 5 | 300 | 5 | 태영
Optimize |   | optimize and add additional features | 5 | 360 | 5 | 태영, 환호




## Testing Plan

### Unit Testing

Each sprint, we will test components and modules with coverage over 80%. The following frameworks will be used for testing

* React: Jest
* Django: Python unit test

### Functional Testing

From sprint 4, we will also test APIs with mock data.

* React: Cypress
* Django: Python test

### Acceptance & integration testing

We will do integration testing by Travis CI.