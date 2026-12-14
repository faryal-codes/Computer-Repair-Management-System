# Computer Repair Management System

A menu-driven **Computer Repair Management System** developed in C++ as a Data Structures and Algorithms (DSA) project. The system helps manage customers, computer devices, spare parts, and repair services through a simple console-based interface.

## Project Overview

The Computer Repair Management System is designed to organize basic repair shop operations. It allows users to add, view, search, update, and delete records while using different data structures to manage information efficiently.

The project demonstrates the practical implementation of Linked Lists, Arrays, and Stacks in C++.

## Features

### 1. Customer Management
- Add new customer records.
- View all customers.
- Search customers using their ID.
- Update customer names and phone numbers.
- Delete customer records.
- Prevent deletion when a customer has associated device or repair records.

### 2. Device Management
- Add new devices associated with customers.
- View all registered devices.
- Search devices using their ID.
- Update device names and reported problems.
- Delete device records.
- Validate customer IDs before adding devices.

### 3. Spare Parts Management
- Add spare parts with ID, name, quantity, and price.
- View available spare parts.
- Search parts using their ID.
- Update part information.
- Delete spare parts.

### 4. Repair & Service Management
- Create new repair records.
- View all repair records.
- Search repairs using their ID.
- Update repair status and charges.
- Delete repair records.
- View the latest repair using Stack Peek.
- Cancel the latest repair using Stack Pop.
- Display recent repair history.

## Data Structures Used

| Data Structure | Implementation |
|---|---|
| Singly Linked List | Customer Records |
| Array | Device Records |
| Singly Linked List | Spare Parts Records |
| Singly Linked List | Repair Records |
| Stack | Repair History and Recent Operations |

### DSA Operations

- **Insertion:** Adding new records.
- **Deletion:** Removing existing records.
- **Traversal:** Displaying records.
- **Searching:** Finding records through IDs.
- **Updating:** Modifying existing information.
- **Push:** Adding repair IDs to the stack.
- **Pop:** Removing the latest repair.
- **Peek:** Viewing the latest repair.
- **LIFO:** Managing recent repairs using Last In, First Out.

## Technologies Used

- **Programming Language:** C++
- **Concepts:** Structures, Pointers, Dynamic Memory Allocation, Functions, Arrays, and Linked Lists.
- **DSA Concepts:** Searching, Insertion, Deletion, Traversal, and Stack Operations.
- **Libraries:** iostream and string.

## Project Structure

```text
Computer-Repair-Management-System/
│
├── main.cpp
└── README.md
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/USERNAME/computer-repair-management-system.git
```

2. Open the project folder.

3. Compile the source code using a C++ compiler:

```bash
g++ main.cpp -o repair_system
```

4. Run the program:

```bash
./repair_system
```

For Windows:

```bash
repair_system.exe
```

## Sample Data

The program loads sample records when it starts, including:

- 5 customers
- 5 computer devices
- 5 spare parts
- 5 repair records

Users can also add and manage their own records during execution.

## Project Objectives

- Understand the practical use of data structures.
- Implement linked lists and stack operations.
- Practice dynamic memory allocation and pointers.
- Develop problem-solving skills using C++.
- Apply DSA concepts to a real-world management scenario.

## Limitations

- The application uses console-based interaction.
- Records are stored in memory and are not permanently saved.
- Sample records are loaded every time the program starts.
- The device array has a maximum capacity of 100 records.

## Course Information

**Project Title:** Computer Repair Management System  
**Course:** Data Structures and Algorithms (DSA)  
**Language:** C++

---

*Developed as an academic project to demonstrate the practical implementation of Data Structures and Algorithms using C++.*
