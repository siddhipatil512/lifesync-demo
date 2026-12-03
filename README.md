# lifesync-demo
</br>
this is my first Git Repository.
</br>
prompt for UI:
Act as a senior full-stack web developer, UI/UX designer, and
software architect.

Build a complete, modern, responsive, fully functional web
application called "LifeSync".

PROJECT NAME:
LifeSync — Your Personal Productivity Dashboard

PROJECT PURPOSE:
LifeSync is a personal productivity web application designed
primarily for students and young professionals. It helps users
organize daily tasks, manage deadlines, set goals, and monitor
their productivity from a single dashboard.

IMPORTANT:
I am a complete beginner in programming.

Therefore:
- Generate working, readable, well-organized code.
- Keep the architecture understandable.
- Avoid unnecessary complexity.
- Do not create a static mockup.
- All visible interactive elements must work.
- Do not leave buttons without functionality.
- Test the application and fix errors before finishing.
- Explain how to run the project locally.

==================================================
1. TECHNOLOGY STACK
==================================================

Use the following technologies:

Frontend:
- React
- Vite
- JavaScript
- Tailwind CSS

Icons:
- Lucide React

Charts:
- Recharts

Data storage:
- Browser Local Storage for the initial version.

Routing:
- React Router if multiple routes are necessary.

IMPORTANT TECHNICAL RULES:

1. Build a client-side application that works locally.
2. Do not require a paid API.
3. Do not require an API key.
4. Do not require a backend for the initial version.
5. Do not add authentication unless it is genuinely needed.
6. Persist tasks, goals, preferences, and settings using
   Local Storage.
7. Structure the code so a backend and database can be added
   in the future.
8. Use reusable React components.
9. Handle empty states, invalid input, and errors gracefully.
10. Do not use fake buttons or nonfunctional controls.

If a requested library is incompatible with the environment,
choose a compatible alternative and explain the change.

==================================================
2. VISUAL DESIGN AND BRAND IDENTITY
==================================================

Create a premium, polished productivity dashboard inspired
by modern SaaS applications.

The design should feel:
- Minimal
- Modern
- Professional
- Calm
- Premium
- Easy to navigate
- Suitable for students and young professionals

Avoid:
- Excessive gradients
- Excessive animations
- Cluttered layouts
- Oversized text
- Too many colors
- Unnecessary decorative elements

COLOR PALETTE:

Primary background:
#F8FAFC

Sidebar background:
#FFFFFF

Primary text:
#0F172A

Secondary text:
#64748B

Primary accent:
#6366F1

Accent hover:
#4F46E5

Success:
#10B981

Warning:
#F59E0B

Danger:
#EF4444

Card background:
#FFFFFF

Borders:
#E2E8F0

Use a consistent spacing system, subtle shadows, rounded
corners, and clear typography.

Use a clean sans-serif font such as Inter.

Cards should have approximately 12–16px border radii.

Use subtle hover transitions and restrained animations.

The application must be fully responsive on:
- Desktop
- Laptop
- Tablet
- Mobile phones

==================================================
3. APPLICATION LAYOUT
==================================================

Create a dashboard with three main areas.

A. LEFT SIDEBAR

The sidebar should contain:

- LifeSync logo and name
- Dashboard
- My Tasks
- Goals
- Calendar
- Settings

At the bottom of the sidebar, display a small productivity
message or motivational quote.

Requirements:
- Highlight the currently selected navigation item.
- Use Lucide icons.
- Clicking an item should navigate to its corresponding page
  or section.
- On mobile, convert the sidebar into a collapsible drawer
  or a compact mobile navigation.
- Ensure all navigation works.

B. TOP NAVIGATION BAR

Include:
- Current page title or breadcrumb
- Search field
- Notification icon
- Theme toggle
- User avatar or initials

The search field must search actual task and goal data.

The notification icon should open a small panel containing
relevant task reminders, such as upcoming deadlines and
overdue tasks.

Do not generate real notifications or request browser
notification permissions unless explicitly needed.

C. MAIN CONTENT AREA

The main area should display the content of the selected
page.

Use a responsive grid system and consistent spacing.

==================================================
4. DASHBOARD PAGE
==================================================

Create an attractive dashboard home page.

HEADER:

Display a time-appropriate greeting:
- Good morning
- Good afternoon
- Good evening

Below it, display:

"Let's make today productive."

Show the current date.

Add a prominent button:
"+ Add New Task"

Clicking the button should open a modal or form.

SUMMARY CARDS:

Create four interactive summary cards:

1. Total Tasks
   Display the number of active tasks.

2. Completed
   Display the number of completed tasks.

3. Pending
   Display the number of incomplete tasks.

4. Completion Rate
   Calculate the percentage of completed tasks.

These values must be calculated from real application data.

They must update immediately when tasks change.

Do not hardcode the statistics.

TODAY'S TASKS:

Display a list of tasks scheduled for today.

Each task should show:
- Completion checkbox
- Task title
- Priority indicator
- Due time, if provided
- Category
- Edit button
- Delete button

Allow users to:
- Mark tasks complete
- Undo completion
- Edit tasks
- Delete tasks
- Change priority
- Filter tasks

Add a "View All Tasks" button that navigates to My Tasks.

UPCOMING DEADLINES:

Show the next five upcoming incomplete tasks with deadlines.

Sort them by their nearest deadline.

Highlight overdue tasks.

PRODUCTIVITY OVERVIEW:

Create a weekly productivity chart showing tasks completed
per day.

Use Recharts.

The chart must use actual task completion data and show
a useful empty state when no historical data exists.

QUICK ACTIONS:

Include buttons for:
- Add Task
- Create Goal
- View Calendar

Each button must perform its intended action.

==================================================
5. MY TASKS PAGE
==================================================

Build a complete task management interface.

TASK CREATION:

Users must be able to create tasks with:

- Task title (required)
- Description (optional)
- Due date (optional)
- Due time (optional)
- Priority
- Category
- Completion status

Priority options:
- High
- Medium
- Low

Default priority:
Medium

Suggested categories:
- Study
- Personal
- Work
- Health
- Other

Allow users to create additional categories if practical.

TASK MANAGEMENT:

Users must be able to:
- Add tasks
- View tasks
- Edit tasks
- Delete tasks
- Mark tasks complete
- Reopen completed tasks
- Change priority
- Change category
- Set or update deadlines

TASK LIST INTERFACE:

Provide two views:
- List view
- Card view

Provide filters:
- All
- Today
- Upcoming
- Completed
- Pending
- Overdue

Provide sorting:
- Due date
- Priority
- Recently created
- Alphabetical order

Provide search functionality.

Show a useful empty state when no tasks exist.

Show a confirmation dialog before permanently deleting
a task.

Prevent empty task titles.

Do not allow malformed dates to break the application.

==================================================
6. GOALS PAGE
==================================================

Create a dedicated goals management page.

Users can create personal goals.

Each goal should contain:
- Goal title
- Description
- Target date
- Goal category
- Progress
- Completion status

Examples:
- Complete 5 chapters this week.
- Learn JavaScript fundamentals.
- Read 20 pages every day.
- Complete a personal project.

Allow users to:
- Create goals
- Edit goals
- Delete goals
- Mark goals complete
- Update progress

Display progress using attractive progress bars.

Calculate goal progress from the actual saved goal data.

If goals have numerical targets, allow users to record
current progress and target values.

Example:
Current progress: 3
Target: 5
Progress: 60%

Show completed and active goals separately.

Persist all goal data in Local Storage.

==================================================
7. CALENDAR PAGE
==================================================

Create a monthly calendar interface.

Requirements:
- Display the current month and year.
- Provide previous-month and next-month navigation.
- Highlight the current date.
- Display tasks on their corresponding due dates.
- Visually distinguish completed and overdue tasks.
- Allow users to select a date.
- Show the tasks associated with the selected date.
- Allow users to create a task directly from a selected date.
- Allow users to edit a task from the calendar.

Use the same task data as the Dashboard and My Tasks pages.

Do not create a separate calendar-only task database.

Ensure dates are handled consistently and avoid unnecessary
timezone conversion errors.

==================================================
8. SETTINGS PAGE
==================================================

Create a working settings page.

Include:

A. APPEARANCE
- Light mode
- Dark mode
- System preference, if practical

Persist the selected theme.

B. PREFERENCES
- Default task priority
- Preferred first day of the week
- Optional compact layout

C. DATA MANAGEMENT
- Export application data as a JSON file.
- Import previously exported JSON data.
- Validate imported data before saving it.
- Provide a confirmation before replacing existing data.
- Reset all application data with an explicit confirmation.

Show a success or error message after every data operation.

IMPORTANT:
Never delete stored data without user confirmation.

==================================================
9. DARK MODE
==================================================

Implement a complete dark theme.

Dark mode must apply consistently to:
- Sidebar
- Navigation bar
- Dashboard cards
- Forms
- Modals
- Buttons
- Charts
- Calendar
- Settings
- Empty states
- Dropdowns

Avoid leaving white backgrounds or unreadable text in dark mode.

Persist the selected theme in Local Storage.

Use accessible text contrast.

==================================================
10. SEARCH AND NOTIFICATIONS
==================================================

GLOBAL SEARCH:

Search across:
- Task titles
- Task descriptions
- Categories
- Goal titles

Display matching results in a clean dropdown or search panel.

Selecting a result should open the relevant task or goal.

NOTIFICATIONS:

Create an in-app notification panel.

Show relevant information such as:
- Overdue tasks
- Tasks due today
- Tasks approaching their deadlines

Calculate notifications from actual saved data.

Do not generate random notifications.

Do not request unnecessary permissions.

==================================================
11. DATA STORAGE AND APPLICATION LOGIC
==================================================

Use Local Storage to persist:

- Tasks
- Goals
- Theme preference
- User interface preferences
- Relevant application settings

Create a consistent data structure.

Each task should have a unique ID and fields similar to:

{
  id: "unique-id",
  title: "Complete assignment",
  description: "",
  dueDate: "YYYY-MM-DD",
  dueTime: "",
  priority: "medium",
  category: "Study",
  completed: false,
  createdAt: "ISO timestamp",
  completedAt: null
}

Use actual generated IDs rather than hardcoding example IDs.

Use null or an equivalent consistent representation when
optional values are absent.

Each goal should have:
- Unique ID
- Title
- Description
- Category
- Target date
- Current progress
- Target value, if applicable
- Completion status
- Creation timestamp

IMPORTANT DATA RULES:

1. Never overwrite existing user data when the application
   starts.
2. Use safe parsing when reading Local Storage.
3. Handle missing or invalid stored data gracefully.
4. Update the UI immediately after mutations.
5. Keep task data consistent across every page.
6. Derive dashboard statistics from saved data.
7. Avoid unnecessary duplicated state.
8. Ensure completed tasks remain available for review.
9. Preserve existing tasks when changing themes or settings.
10. Include reasonable error handling.

You may include optional demo data on the first launch, but
make it easy to dismiss or clear.

Prefer an empty state with a clear call to action if demo data
would make the application confusing.

==================================================
12. USER EXPERIENCE
==================================================

Implement:
- Toast messages for successful actions
- Clear validation messages
- Loading indicators when needed
- Confirmation dialogs for destructive actions
- Helpful empty states
- Keyboard-accessible forms
- Visible focus indicators
- Accessible button labels
- Responsive navigation
- Smooth but restrained transitions

All forms should be usable with a keyboard.

Ensure buttons have descriptive labels for screen readers.

Do not rely on color alone to communicate priority or status.

Use semantic HTML elements.

==================================================
13. CODE QUALITY
==================================================

Organize the application into reusable components.

A possible structure is:

src/
  components/
    Sidebar.jsx
    Topbar.jsx
    TaskCard.jsx
    TaskForm.jsx
    SummaryCard.jsx
    GoalCard.jsx
    CalendarView.jsx
    Modal.jsx
    Toast.jsx

  pages/
    Dashboard.jsx
    Tasks.jsx
    Goals.jsx
    Calendar.jsx
    Settings.jsx

  hooks/
    useTasks.js
    useGoals.js
    useTheme.js

  utils/
    storage.js
    dateUtils.js
    statistics.js

  App.jsx
  main.jsx
  index.css

You may adjust the structure when necessary.

Avoid putting the entire application into one enormous file.

Use clear variable names and small functions.

Avoid unnecessary dependencies.

Do not use fake data to calculate real statistics.

Do not leave TODO comments for essential functionality.

Do not include exposed secrets or API keys.

==================================================
14. TESTING REQUIREMENTS
==================================================

After implementation:

1. Install required dependencies.
2. Start the development server.
3. Confirm that the application builds successfully.
4. Check for JavaScript errors.
5. Check browser console errors.
6. Test task creation.
7. Test task editing.
8. Test task deletion.
9. Test task completion and reopening.
10. Refresh the browser and verify persistence.
11. Test goal creation and progress updates.
12. Test dashboard statistics.
13. Test search and filtering.
14. Test calendar navigation.
15. Test light and dark themes.
16. Test data export and import.
17. Test empty states.
18. Check desktop and mobile layouts.
19. Verify that existing user data is not accidentally lost.

Fix all important errors you discover.

Do not claim a test passed unless you actually performed it.

==================================================
15. IMPLEMENTATION STRATEGY
==================================================

Build the project in this order:

Phase 1:
Set up the project and create the visual layout.

Phase 2:
Implement the reusable components and navigation.

Phase 3:
Implement task creation, editing, completion, and deletion.

Phase 4:
Implement Local Storage persistence.

Phase 5:
Implement goals and progress tracking.

Phase 6:
Implement dashboard statistics and charts.

Phase 7:
Implement the calendar.

Phase 8:
Implement search, notifications, and filters.

Phase 9:
Implement settings, dark mode, and data export/import.

Phase 10:
Test, debug, and polish the complete application.

Do not stop after creating the layout.

Continue implementing the functionality until the requested
core features work.

If the entire project cannot be completed in one pass,
finish a working core version first, then continue with the
remaining phases.

==================================================
16. FINAL DELIVERABLES
==================================================

When finished, provide:

1. A fully functional LifeSync application.
2. All source code in the project folder.
3. A clean and responsive interface.
4. Working task management.
5. Working goal management.
6. Persistent browser storage.
7. Functional dashboard statistics.
8. A working calendar.
9. Light and dark themes.
10. Search, filters, and notifications.
11. Settings and data export/import.
12. Instructions for running the project locally.
13. Instructions for building the production version.
14. Instructions for publishing the website.
15. A short explanation of the project structure.

Explain commands in beginner-friendly language.

Do not assume that I already know how to use a terminal.

If you encounter an error, investigate and fix it instead
of merely telling me that an error occurred.

FINAL INSTRUCTION:

Start by inspecting the project environment.

Then build LifeSync according to the requirements above.

Prioritize a polished user interface, reliable functionality,
readable code, and a working end-to-end experience.

Do not ask me unnecessary questions.

Make sensible design decisions and begin implementation.

