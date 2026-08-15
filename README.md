# Java Binary Search

A simple Java program that searches for an element in a **sorted array** using the Binary Search algorithm.

## Author

**Shaik Bhanu**

## Repository Name

`shaikbhanu-java-binary-search`

## File Name

`BinarySearch.java`

## Description

Binary Search repeatedly divides a sorted array into two halves to efficiently find a given element.

> **Note:** The array must be entered in sorted order.

## Features

* Accepts sorted array elements from the user
* Accepts an element to search
* Uses the Binary Search algorithm
* Displays the position if the element is found
* Displays a message if the element is not found

## Requirements

* Java JDK 8 or later

## How to Run

Compile the program:

```bash
javac BinarySearch.java
```

Run the program:

```bash
java BinarySearch
```

## Example

```text
Enter number of elements: 5
Enter 5 elements in sorted order:
10 20 30 40 50
Enter element to search: 40
Element found at position: 4
```

## Algorithm

1. Read the number of elements.
2. Read the elements in sorted order.
3. Read the element to search.
4. Find the middle element.
5. If the middle element matches the search element, return its position.
6. If the search element is greater, search the right half.
7. If the search element is smaller, search the left half.
8. Repeat until the element is found or the search range becomes empty.

## Time Complexity

* Best Case: **O(1)**
* Average Case: **O(log n)**
* Worst Case: **O(log n)**

## Space Complexity

**O(1)** auxiliary space.

## Repository Structure

```text
shaikbhanu-java-binary-search/
│
├── BinarySearch.java
└── README.md
```

## License

This project is created for educational purposes.

## Author

Shaik Bhanu
