## System Architecture
<img width="953" alt="SystemArchitecture" src="https://user-images.githubusercontent.com/61928634/197326883-dba48526-c422-493b-95cb-67cbd41db008.PNG">

* Frontend
* Backend

## Backend
### Model ER-Diagram

This is the structure of Django model we will use.
![Main](https://user-images.githubusercontent.com/61928634/197334779-84339272-0e58-4409-a4ef-033c1c081bd3.png)

### Backend API

**Model** | **API** | **GET** | **POST** | **PUT** | **DELETE**
-- | -- | -- | -- | -- | --
Book | /api/book/ | Get book info at most 1000 queriable by title, author, and tag | Create new book | X | X
  | /api/book/:id/ | Get specified book info | X | Edit book info | Delete book
(LendInfo) | /api/lend/ | Get lend info and book info queriable by title, author, and tag | Create register | X | X
  | /api/lend/:id/ | Get specified lend info | X | Edit lend info | Delete lend info
  | /api/lend/user/ | Get lend info specified user lended | X | X | X
(BorrowInfo) | /api/borrow/ | X | Create new borrow | X | X
  | /api/borrow/:id/ | X | X | Edit borrow state | X
  | /api/borrow/user/ | Get borrow info specified user lended | X | X | X

## Frontend

### View
![view의 복사본 drawio (1)](https://user-images.githubusercontent.com/61928634/197336605-1342e094-6c27-4a86-983b-8692f1280fe0.png)


### Frontend Components
![Components drawio (1)](https://user-images.githubusercontent.com/61928634/197340534-d13827cc-185f-45a8-9a6b-cb57e80decad.png)

### Frontend Description

### Frontend Components Relationship

### States of Reducer

### Actions of Reducer

### Axios Design 

## Implementation Plan
![sprint](https://user-images.githubusercontent.com/61928634/197341321-dcbd666d-4bda-4460-99df-3efffed35367.png)

### Project Development Dependencies

### Feature-task difficulties & sprint

## Testing Plan

