# Clinic Appointment Scheduler

A Java console application for coordinating patients, doctors and a clinic reception desk. A patient can request a visit, see available times, book a slot and cancel an existing appointment. Each role sees a different menu after signing in.

![Clinic console roles and their available actions](docs/images/guide.png)

## Run the console

Use a JDK with `javac` and `java`. From the repository root in a POSIX shell:

```sh
mkdir -p out
javac -d out src/clinic/*.java
java -cp out clinic.Main
```

In an IDE, mark `src` as the source directory, run `clinic.Main`, and set the working directory to the repository root. The application resolves its [data directory](data/) relative to that working directory.

## Try a patient visit

1. Choose **Signup**, enter sample details, select the **PATIENT** role and sign in.
2. Choose **Book Appointment**. Enter a date. The system uses the condition from patient registration to find a doctor and show available times.
3. Open **View My Appointments**, note the appointment ID, then use it to try cancellation.
4. A doctor can view assigned appointments. Receptionists can generate a daily report. The administrator can add and list doctors.

## Design and storage

[Main.java](src/clinic/Main.java) presents the menus. [AuthManager.java](src/clinic/AuthManager.java) handles sign-in and roles. [Schedule.java](src/clinic/Schedule.java) combines weekly availability with booked slots. [FileManager.java](src/clinic/FileManager.java) persists records in text files across runs. Use fictional patient details and throwaway passwords for this coursework demo because its files store readable records.

[Phase 1 project analysis](Phase1/) · [Phase 2 design documents](Phase2/) · [Example console sessions](outputs/)

## Team

- **Bondada Manoj Kumar (AM.SC.U4CSE25210)** – System design, core logic implementation  
- **Kommineni Yashwanth (AM.SC.U4CSE25228)** – UML diagrams and documentation  
- **Pagidela Obulesu (AM.SC.U4CSE25267)** – Testing and debugging  
- **Bandela Gowtham Sai (AM.SC.U4CSE25208)** – File handling and system integration
