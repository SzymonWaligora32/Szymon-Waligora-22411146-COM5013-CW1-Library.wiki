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

## CLI menu
### Text menu:
1. Add book
2. Search by ID
3. Search by title
4. Borrow book
5. Return book
6. List all books
7. List overdue books
0. Exit

# Testing

## Test 1 - Testing empty data structure
<img width="363" height="124" alt="image" src="https://github.com/user-attachments/assets/d019a898-42ef-43f1-a29f-8595f7fd8150" />
This test shows that all data structures return safe default values (None or empty lists) when no data is present, demonstrating correct handling of empty states without crashing.

##  Test 2 - Testing Null-like Values
<img width="606" height="107" alt="image" src="https://github.com/user-attachments/assets/04529540-c45d-4890-ae71-a8b1f45a5f41" />
This test shows that the system accepts unusual values such as empty strings or '0' IDs without errors, proving that the data structures can handle null-like or edge-case inputs correctly.

## Test 3 - Testing Large Dataset
<img width="362" height="125" alt="image" src="https://github.com/user-attachments/assets/51308f9c-1665-445b-9a66-421b743a1879" />
This test shows that the HashTable can efficiently insert and retrieve very large numbers of items, confirming the expected O(1) average-case performance even under heavy load.

## Test 4 - Testing Handling Large (>64-bit) Data Types
<img width="1167" height="106" alt="image" src="https://github.com/user-attachments/assets/faba9b31-f811-40c2-afd0-1f0bcf53338f" />
This test shows that Python can store and process extremely large (>64-bit) values safely, and the library system can attach and handle such data without failure.