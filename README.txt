DIGITAL DETOX – COMPLETE PROTOTYPE

Files:
- index.html       Home dashboard, progress, reminders, healthy activity ideas
- tracker.html     Manual screen-time log by device and usage category
- goals.html       Daily screen-time goal and progress
- challenges.html  Six daily challenges with points and rewards
- statistics.html  Seven-day chart and success indicators
- style.css        Responsive visual design
- script.js        App logic, Arabic/English and dark/light mode toggles, and local storage

HOW TO RUN:
1. Extract the ZIP file.
2. Open index.html in a modern browser (Chrome or Edge recommended).
3. Navigate using the sidebar. Pages now switch inside the app without reloading; on phones, swipe the navigation bar horizontally. Use the top-right controls to switch language and choose light or dark mode; the app remembers both preferences.
4. Add screen-time entries, set a goal, complete challenges and view statistics.

IMPORTANT PROTOTYPE LIMITATIONS:
- Screen time is entered manually. A normal HTML website cannot automatically read total usage across a phone, tablet, and other apps.
- Browser reminders require notification permission and work only while the website is open. They are periodic break reminders, not automatic detection of long screen sessions.
- Data is stored locally in this browser using localStorage. It is not synced between devices and may be lost if browser site data is cleared.
- Weekly statistics are calculated from entries saved in the last seven calendar days.

For a real mobile app, automatic device-usage access would require native Android/iOS development and the relevant operating-system permissions and restrictions.
