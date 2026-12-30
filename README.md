# Hospital Patient Record Management System

A C++ console program that manages patient records, an emergency queue and treatment history using data structures written from scratch.

## Overview

The program simulates the daily work of a small hospital. Staff can register patients, send urgent cases to an emergency queue, and record treatments that can be undone.

## Data structures

| Structure | Used for |
|---|---|
| Linked list | Storing all patient records |
| Queue | Emergency patients, treated in order of arrival |
| Stack | Treatment history, with undo for the last treatment |

## Features

- Add, view, search, update and delete patient records
- Reject duplicate patient IDs
- Add patients to the emergency queue, treat the next one, and show who is waiting
- Assign a treatment, undo the last one, and view the treatment history

## Tools used

C++ with the standard library only

## What is in the repo

| Folder | Contents |
|---|---|
| `src/` | The full program in one file |

## How to run it

```bash
g++ -o hospital src/hospital_management.cpp
./hospital
```

On Windows, run `hospital.exe`. Choose an option from the menu, and enter `0` to exit.

## Team

Team project by Najeyah Waseem and Sara Imran.

This is a copy of the [original team repository](https://github.com/saraimran-dev/Data-Structures-and-Algorithms-CS2011).

## Course and licence

CS2011 Data Structures and Algorithms, Effat University, Spring 2025. Shared for academic and portfolio use.
