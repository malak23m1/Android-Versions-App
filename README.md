Name: Malak Yousef Selmi
College: College of Computers and Information Technology
Specialization: Computer Science
D. Ibrahim Kawarea

-----------------------------------------------------------------------------------------------------------------------------------------

# Android Versions App - Assignment 2

## Project Overview
This Android application showcases a historical list of 12 Android version releases (from Donut to Oreo). The main objective of this assignment was to build a clean, efficient, and interactive list using modern Android UI components like `RecyclerView` and `CardView`.

## Features Implemented

### Core Tasks (Tasks 1-5):
*   **RecyclerView Integration:** Integrated a `RecyclerView` in the main layout, controlled by a vertical `LinearLayoutManager` to display the list efficiently.
*   **Custom Item Layout:** Built a custom item view (`version_item.xml`) enclosed inside a `CardView` to give a modern card look with rounded corners and elevation.
*   **Data Model & Adapter:** Created an `AndroidVersion` data model and a custom `AndroidVersionAdapter` to bind data fields (logos, names, and versions) to the UI components.
*   **Complete Dataset:** Populated the list with exactly 12 historical Android versions, featuring dedicated drawable resource logos for each.
*   **User Interaction:** Implemented a click listener inside the `ViewHolder`. Tapping any list item triggers a responsive **Toast message** displaying the selected version details, e.g., *"You selected: KitKat (4.4 – 4.4.4)"*.

### Advanced Tasks:
*   **Task 6 - Alternate Row Colors:** Enhanced list readability by dynamically changing background colors programmatically. It alternates between pure white (`#FFFFFF`) for odd rows and a custom light sky blue (`#E0F7FA`) for even rows.
*   **Task 8 - Responsive Layout:** Structured the card layout using a flexible `ConstraintLayout` to guarantee the text views and logos scale seamlessly across all screen sizes and densities.

## How to Run
1. Clone or download this repository.
2. Open the project folder using **Android Studio**.
3. Sync Gradle and run the application on an Android Emulator or a physical device (API 21 or higher).
4. Scroll through the interface and click any item to see the interactive toast feedback.

## Submission Requirements
* **الكود المصدري:** متوفر بالكامل داخل المجلد المضغوط المرفوع للمنصة.
*   **Demo Video:** [https://drive.google.com/file/d/12ug8RHAYBoAOBr4hXTiwECarFYRRqpEn/view?usp=sharing]
