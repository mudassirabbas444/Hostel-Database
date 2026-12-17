# Hostel Management Database App (Java Swing and Oracle)

A Java Swing desktop application for managing hostel data (students, rooms, rent, mess, parking, laundry, employees and complaints) stored in an Oracle database through JDBC.

## Overview

This is a NetBeans-style Swing project (`.form` files sit next to each `.java` screen). A login screen takes a branch number and opens a home menu with one management screen per hostel area. Each screen inserts and deletes rows in an Oracle database using JDBC prepared statements.

## Features

- Home menu with Manage Room, Manage Student, Manage Parking, Manage Mess, Manage Rent, Manage Laundry, Manage Employee and Manage Complaint, plus Logout and Exit with confirmation
- Add a new branch (branch number and number of rooms)
- Room management (room number, rent, branch), which also increments the occupied room count of a branch
- Student records (id, CNIC, name, room, address, institute): add and delete
- Parking slots (slot, vehicle registration number, student id): add and delete
- Mess schedule (meal type, start and end time, assigned cook): add and delete
- Rent records: delete by rent id
- Laundry records (laundry number, number of clothes, student id): add
- Employee records (id, CNIC, name, address, branch): add and delete, with sweeper assignments (sweeper id, employee id, assigned floor)
- Complaints (id, description, student id): add and delete

## Tech stack

- Java with Swing (NetBeans GUI Builder forms, `AbsoluteLayout`)
- JDBC with the Oracle thin driver (`oracle.jdbc.driver.OracleDriver`)
- Oracle Database (Express Edition style service `xepdb1` on `localhost:1521`)

## Project structure

```
Hostel-Database/
  HostelDb.iml                 IntelliJ IDEA module file
  manifest.mf                  JAR manifest
  src/
    Project/
      ConnectionProvider.java  Opens the Oracle JDBC connection
    hosteldb/
      Login.java               Branch number login and Add New Branch entry
      Home1.java               Home menu
      addNewBranch.java        Branch creation form
      room.java, Student.java, Parking.java, Mess.java, Cook.java,
      Rent.java, Laundry.java, Employee.java, Sweeper.java, Complaint.java
                               Management screens, each with a matching .form file
      *.png                    Icons and background images
```

## Prerequisites

- JDK 8 or newer
- Oracle Database reachable at `localhost:1521` with service name `xepdb1`
- Oracle JDBC driver JAR (for example `ojdbc8.jar` or `ojdbc11.jar`)
- The NetBeans `AbsoluteLayout` library (`org.netbeans.lib.awtextra`), which the generated forms use. It ships with NetBeans as `AbsoluteLayout.jar`.

## Database setup

The repository has no SQL script, so create the tables yourself in an Oracle schema. The code uses:

- `Branch` (branch_no, no_of_rooms, rooms_occupied)
- `Room` (room_no, rent, branch_no)
- `Studenth` (s_id, cnic, fname, lname, room_no, house_no, street, city, institute)
- `Parking` (slot, vehicle_regno, s_id)
- `Mess` (meal_type, start_time, end_time, assigned_cook)
- `Rent` (r_id, and related columns)
- `Laundry` (l_no, no_of_clothes, s_id)
- `Employeeh` (e_id, cnic, fname, lname, house_no, street, city, branch_no)
- `Sweeper` (sweeper_Id, e_id, assigned_floor)
- `Complaint` (c_id, description, s_id)

The JDBC URL, user name and password are hard-coded in `src/Project/ConnectionProvider.java`. Change them to match your Oracle setup. If the connection fails, `getCon()` returns `null`.

## How to build and run

From the repository root, with the Oracle driver and `AbsoluteLayout.jar` in a `lib` folder:

```
mkdir -p out
javac -cp "lib/ojdbc11.jar:lib/AbsoluteLayout.jar" -d out src/Project/*.java src/hosteldb/*.java
cp src/hosteldb/*.png out/hosteldb/
java -cp "out:lib/ojdbc11.jar:lib/AbsoluteLayout.jar" hosteldb.Login
```

On Windows, use `;` instead of `:` in the classpath and `copy` for the images. You can also open the folder in NetBeans or IntelliJ IDEA, add the two JARs as libraries, and run `hosteldb.Login`.

## Usage

- Start `hosteldb.Login`. Enter a branch number and click Login to open the home menu, or click Add New Branch to create a branch first. The login button opens the home menu without validating the branch number against the database.
- From the home menu, open a management screen, fill in the fields and use the Save or Delete buttons.
- Use Logout to return to the login screen, or Exit to close the application (both ask for confirmation).
