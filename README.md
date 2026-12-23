# Parcel Collection and Queue Management System

## Keeping a busy counter moving

<a href="https://dev.java"><img src="docs/badge-java.svg" alt="Java"></a>
<a href="https://docs.oracle.com/javase/tutorial/uiswing/"><img src="docs/badge-java-swing.svg" alt="Java Swing"></a>
<a href="https://developer.mozilla.org/en-US/docs/Glossary/MVC"><img src="docs/badge-mvc.svg" alt="MVC"></a>
<a href="https://www.rfc-editor.org/rfc/rfc4180"><img src="docs/badge-csv-files.svg" alt="CSV files"></a>

**The queue, the parcels and the fees, all on one screen.**

<picture><source media="(max-width: 520px)" srcset="docs/overview-small.svg"><source media="(max-width: 1011px)" srcset="docs/overview-medium.svg"><img src="docs/overview.svg" width="100%" alt="Customer operations. Problem: At a busy counter, staff lose time finding parcels and working out fees. Solution: A Java desktop app with the queue, the parcels and the fees on one screen. Impact: Each customer is served in fewer steps and charged by the same rules."></picture>

## What staff see

The queue is on the left, the parcels are on the right, and the next customer’s parcel is already found at the bottom.

![The app, with the customer queue on the left, parcels waiting on the right, and the next parcel’s details and action buttons below](docs/depot-screen.png)

## Architecture

<picture><source media="(max-width: 520px)" srcset="docs/system-small.svg"><source media="(max-width: 1011px)" srcset="docs/system-medium.svg"><img src="docs/system.svg" width="100%" alt="Architecture. CSV files: Load customers and parcels. Java: Finds the parcel and sets the fee. Java Swing: Puts it all on one screen for staff. Text report: Saved even when the app closes."></picture>

## Built with

| Technology | What it does here |
| --- | --- |
| **Java** | Runs the queue, parcels and fees |
| **Java Swing** | Draws the screen staff use |
| **MVC** | Keeps the screen, rules and data separate |
| **CSV files** | Load the customers and parcels |

*University project, 2024–2025, using made-up customers*

---

<details>
<summary><b>For the technically curious: how it works and how to set it up</b></summary>
<br>

### How it works, step by step

One click, followed through the app. The controller is the link between the screen and the rules, so either can change without breaking the other.

<picture><source media="(max-width: 520px)" srcset="docs/architecture-small.svg"><source media="(max-width: 1011px)" srcset="docs/architecture-medium.svg"><img src="docs/architecture.svg" width="100%" alt="One example followed through the system. 1. Screen (Java Swing, WorkerGUI): Next in the queue, Customer Andrew, Parcel X919, Process Parcel. 2. Controller (Java, WorkerController): When it’s clicked, Collects the parcel, Asks for the fee, Shows it on screen. 3. Depot rules (Java, Worker): Parcel X919, Parcel found, Fee £10.80, Status collected. 4. Report (Text file): After Andrew, Collected X919, Its fee £10.80, Total so far £10.80."></picture>

### How the fee is calculated

Four charges are added together by one set of rules, so every parcel is priced the same way.

<picture><source media="(max-width: 520px)" srcset="docs/fee-small.svg"><source media="(max-width: 1011px)" srcset="docs/fee-medium.svg"><img src="docs/fee.svg" width="100%" alt="Collection: The standard charge for every parcel £4.80. Size: The parcel is within the standard size £2.00. Weight: 5 kg £1.00. Storage: 10 days in the depot, at 30p a day £3.00. Andrew pays £10.80"></picture>

### Before starting

- Java 17 or newer

### Set it up

1. Download the project.

   ```bash
   git clone https://github.com/abdulla777084/Parcel-Collection-and-Queue-Management-System.git
   cd Parcel-Collection-and-Queue-Management-System
   ```

2. Build it.

   ```bash
   javac -d out src/*/*.java
   ```

3. Start the app from the same folder, so it can find the sample customers and parcels.

   ```bash
   java -cp out Main.ManagerMain
   ```

4. Select **Process Parcel** to serve the first customer.

5. Select **Generate Output Report** to save the day’s collections and fees.


### Inside the code

| Folder | What it does |
| --- | --- |
| `Model` | Customers, parcels, the queue and the fee rules |
| `View` | The main screen and the forms for adding customers and parcels |
| `Controller` | Connects the buttons to the rules |
| `Log` | Keeps one shared record of events (a singleton) |
| `Main` | Starts the app |

Parcels are kept in order of customer surname with a `TreeSet`.

</details>
