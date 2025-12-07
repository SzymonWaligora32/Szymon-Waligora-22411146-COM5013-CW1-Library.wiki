# Plan
## Store books
* Each book has: book_id, title, author, subject, is_on_loan, due_date, borrower_id.
* Stored in a hash table (separate chaining) keyed by book_id.

## Search
* Search by book ID (exact).
* Search by title (exact + prefix) using a BST index.
* Later (optional): search by author / subject.

## Borrow and return

* borrow_book(book_id, user_id)
* return_book(book_id)
* A queue (FIFO) per book for reservations.

## Reports / listings

* List all books.
* List all books sorted by title (using sorted() → Timsort, O(n log n)).
* List overdue books.

## Simple CLI menu
### Text menu like:
1. Add book
2. Search by ID
3. Search by title
4. Borrow book
5. Return book
6. List all books
7. List overdue books
0. Exit
