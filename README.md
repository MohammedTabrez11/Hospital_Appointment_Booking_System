# Hospital Appointment Booking System

A console-based **Hospital Appointment Booking System** developed in **C**. The application provides a simple interface for managing users and booking hospital appointments.

The project is organized into separate modules for authentication, appointment management, and the main menu, with data stored using a text-based database.

## Features

* User authentication
* Appointment booking and management
* Menu-driven console interface
* Modular program structure
* Text-file-based data storage
* Separate source and header files for different functionalities

## Project Structure

```text
Hospital_Appointment_Booking_System/
│
├── main.c
├── main_menu.c
├── main_menu.h
│
├── authentication.c
├── authentication.h
│
├── appointment.c
├── appointment.h
│
├── database.txt
├── README.md
├── LICENSE
└── .gitignore
```

## Modules

### Authentication

The authentication module handles user-related functionality.

```text
authentication.c
authentication.h
```

### Appointment Management

The appointment module contains the functionality related to hospital appointment booking and management.

```text
appointment.c
appointment.h
```

### Main Menu

The main menu module manages the interaction between the user and different features of the application.

```text
main_menu.c
main_menu.h
```

### Database

The application uses a text file for storing application data.

```text
database.txt
```

## Getting Started

### Prerequisites

You need a C compiler such as GCC.

On Ubuntu, Debian, or Zorin OS:

```bash
sudo apt install build-essential
```

### Clone the Repository

```bash
git clone https://github.com/MohammedTabrez11/Hospital_Appointment_Booking_System.git
```

Navigate to the project directory:

```bash
cd Hospital_Appointment_Booking_System
```

### Compile

Compile all the C source files:

```bash
gcc main.c main_menu.c authentication.c appointment.c -o hospital
```

### Run

```bash
./hospital
```

## Technologies Used

* **C Programming Language**
* **GCC Compiler**
* **File Handling**
* **Modular Programming**
* **Text-Based Data Storage**

## Future Improvements

Possible enhancements include:

* Password encryption or hashing
* Doctor management
* Patient profile management
* Appointment cancellation and rescheduling
* Search functionality
* Improved input validation
* Database integration using MySQL or SQLite
* Graphical User Interface
* Role-based access for administrators, doctors, and patients

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for more details.

## Author

**Mohammed Tabrez Qureshi**

GitHub: [MohammedTabrez11](https://github.com/MohammedTabrez11?utm_source=chatgpt.com)
