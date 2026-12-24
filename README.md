# College Management System (GUI)

![C++](https://img.shields.io/badge/C++17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Qt](https://img.shields.io/badge/Qt_Widgets-41CD52?style=flat-square&logo=qt&logoColor=white)
[![Release](https://img.shields.io/github/v/release/CybrAdm/College-Management-System-GUI?style=flat-square)](https://github.com/CybrAdm/College-Management-System-GUI/releases/latest)

A desktop application for running a college: courses, grades, schedules, and appointments. It rebuilds our [console version](https://github.com/CybrAdm/College-Management-System) with a full Qt interface, notifications, and saved data.

**[Download the latest Windows release](https://github.com/CybrAdm/College-Management-System-GUI/releases/latest)**, extract it, and run `CollegeSystem.exe`. No setup is needed.

## Features

| Students | Academic staff | Administration |
|---|---|---|
| Register for and drop courses | Choose teaching courses | Add, remove, and view courses |
| View grades, GPA, and charts | Enter final, practical, year work, and quiz grades | Set course schedules, with conflict detection |
| Request staff appointments | Approve or reject appointments | Set exam schedules |
| View course and exam timetables | View the top five students in a course | Notify students of schedule changes |

**Across the app**
- Light and dark themes
- Notification centre with unread badges
- Three-step password reset
- Automatic saving on close and loading on start

## Demo accounts

| Role | ID | Password |
|---|---|---|
| Student | `100000` | `123` |
| Staff | `200000` | `256` |
| Admin | `300000` | `256` |

## Build from source

**You need:** Qt 6 with Qt Creator, and a MinGW or MSVC kit.

```bash
git clone https://github.com/CybrAdm/College-Management-System-GUI.git
```

Open `CollegeSystem.pro` in Qt Creator, choose your kit, then build and run.

## Project structure

```
main.cpp                     application entry point
MainWindow.*                 main window, login, sign-up, shared UI
MainWindow_Student.cpp       student pages
MainWindow_Staff.cpp         staff pages
MainWindow_Admin.cpp         administration pages
MainWindow_Messages.cpp      notifications
ForgotPasswordDialog.*       password reset
Logic.*                      grading, GPA, saving and loading
DataStructures.h             data model
StyleHelpers.h, ThemeState.h styling and themes
```

The interface is kept apart from the logic, so grading and storage rules live in `Logic.cpp` and not in the pages. Data is stored in `college_data.dat` using `QDataStream`. See [`SAVE_LOAD.txt`](SAVE_LOAD.txt) for details.

## Team

Adam Ahmed Abdelbaset · Yousef Allam Abdullah · Marwan Mohammed Abed · Yousef Ehab Makram · Salah Eldin Ibrahim · Malek Mohammed ElShazly · Philopater Farag Nabih
