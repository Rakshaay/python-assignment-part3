# Assignment — File I/O, APIs and Exception Handling

## Overview

This assignment demonstrates the use of Python for file handling, API integration, exception handling, and logging. Each task is implemented with proper error handling to ensure the program runs reliably.

---

## Project Structure

```
assignment-01-<your-id>/
│
├── task1.ipynb
├── python_notes.txt
│
├── task2.ipynb
│
├── task3.ipynb
│
├── task4.ipynb
├── error_log.txt
│
└── README.md
```

---

## Task 1 — File Read and Write

* Created a file named python_notes.txt using write mode
* Added five lines of Python notes
* Appended two additional lines using append mode
* Read the file and printed each line with numbering
* Counted total number of lines
* Implemented keyword search (case-insensitive)

---

## Task 2 — API Integration

* Fetched 20 products using a GET request
* Displayed product details in a formatted table
* Filtered products with rating greater than or equal to 4.5
* Sorted filtered products by price in descending order
* Retrieved products from the laptops category
* Sent a POST request to simulate adding a product

---

## Task 3 — Exception Handling

Part A:

* Implemented safe_divide(a, b)
* Handled ZeroDivisionError and TypeError

Part B:

* Implemented read_file_safe(filename)
* Handled FileNotFoundError
* Used finally block for confirmation

Part C:

* Added exception handling for API calls
* Handled ConnectionError, Timeout, and general exceptions

Part D:

* Implemented input validation loop
* Ensured valid product ID input
* Handled API responses (200 and 404)

---

## Task 4 — Logging to File

* Created an error logging system
* Logged errors into error_log.txt
* Used timestamps with datetime module
* Logged connection errors and HTTP errors
* Displayed log file content

---

## Technologies Used

* Python 3
* requests library
* datetime module

---

## How to Run

1. Open the notebooks in Jupyter or Google Colab
2. Run all cells in sequence
3. Ensure internet connection for API tasks
4. Download generated files if using Colab

---

## Notes

* DummyJSON API is a mock API
* Error handling prevents program crashes
* Logging helps track errors

---

## Conclusion

This assignment demonstrates practical use of Python for file operations, API handling, exception handling, and logging in a structured manner.

