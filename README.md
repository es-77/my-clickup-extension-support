# ClickUp Automer Chrome Extension

**ClickUp Automer** is a powerful Chrome Extension designed to automate repetitive task updates in ClickUp. It helps developers and project managers quickly process their daily task list by automating status changes, time logging, and commenting.

## 🚀 Features

*   **Smart Task Discovery**: Automatically finds all tasks in your current view that are due **"Today"**.
*   **Status Filter**: Choose to only process tasks that match a specific *Current Status* (e.g., only move "TO DO" tasks).
*   **Status Update**: Automatically change the status of processed tasks (e.g., move to "IN PROGRESS" or "COMPLETE").
*   **Time Tracking**:
    *   **Billable Time**: Adds a specific number of hours to the "Billable Time" custom field.
    *   **Tracked Time**: Adds a duration (e.g., "30m", "1h") to the native ClickUp time tracker.
*   **Description Updates**: Append or overwrite the main task description.
*   **Auto-Commenting**: Post a standard update or commit message to the task comments.
*   **Safety First**:
    *   Uses robust selectors to handle ClickUp's dynamic UI.
    *   Includes crash prevention and intelligent retries.
    *   Stops automatically if you navigate away or an error occurs.


## ⚙️ How It Works

The extension works by automating your interactions with the ClickUp web interface, simulating a human user to ensure accuracy and compliance with ClickUp's data flow.

1.  **Scanning**: The extension scans your currently open List View for tasks that are due **"Today"**. It identifies these tasks by reading the visible rows on your screen.
2.  **Interaction**: For each identified task, it programmatically clicks to open the **Task Detail Modal**.
3.  **Modification**: Once the modal is open, it finds the specific fields (Status, Custom Fields, Description, Comments, Time Tracker) using robust selectors and updates them based on your configuration.
4.  **Saving**: It simulates user input events (typing, clicking) to ensure ClickUp's auto-save triggers, then closes the modal.
5.  **Repetition**: It repeats this process for every matching task in the list.

## 🛠️ Installation

1.  Clone or download this repository to your local machine.
2.  Open **Google Chrome** and navigate to `chrome://extensions/`.
3.  Enable **Developer mode** (toggle switch in the top right corner).
4.  Click **Load unpacked**.
5.  Select the folder containing this extension (the folder with `manifest.json`).
6.  The **ClickUp Automer** icon should appear in your toolbar.

## 📖 Usage

1.  **Navigate to ClickUp**: Open your ClickUp Workspace and go to a List view containing your tasks.
2.  **Open the Extension**: Click the purple extension icon in your Chrome toolbar.
3.  **Configure Actions**:
    *   **Current Status (From)**: (Optional) Select a status to filter by. Only tasks in this status will be touched.
    *   **Target Status (To)**: Select the new status you want to apply.
    *   **Billable Time**: Enter hours (e.g. `8`).
    *   **Track Time**: Enter duration (e.g. `1h`, `30m`).
    *   **Task Description**: Enter text to update the main description.
    *   **Commit / Comment**: Enter a comment to post on the task.
4.  **Schedule (Optional)**:
    *   Set a date and time in the **Schedule Execution** field.
    *   Click **Schedule**. The extension will automatically run at the set time (ensure your browser is open).
5.  **Run Now**: Click **Run Automation** to start immediately.
6.  **Watch it Work**: The extension will open each task modal, perform the actions, save changes, and close the modal automatically.

## ⚠️ Notes

*   **Do not interact with the page** while the automation is running to avoid interfering with the click actions.
*   The automation relies on the DOM structure of ClickUp 3.0. If ClickUp updates their layout significantly, selectors may need updates.

## Privacy

This extension runs entirely locally on your browser. No data is sent to external servers. It only interacts with the ClickUp tab you have open.

## 👨‍💻 Author

**Emmanuel Saleem**

*   📧 Email: [emmanuelsaleem098765@gmail.com](mailto:emmanuelsaleem098765@gmail.com)
*   🔗 LinkedIn: [Emmanuel Saleem](https://www.linkedin.com/in/es77/?originalSubdomain=pk)
*   🐞 Report Issues: [GitHub Issues](https://github.com/es-77/my-clickup-extension-support/issues)

