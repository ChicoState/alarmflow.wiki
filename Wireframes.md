# Wireframes
This page introduces the AlarmFlow wireframes and explains how users complete the key task of setting alarms. We will follow Mark Miller’s scenario from “Personas and Scenarios.” Mark wants to set six alarms at five-minute intervals between 6:00 AM and 6:25 AM, and he wants to do so with as few taps as possible before going to sleep.

The wireframe shows the continuous flow of the process, from opening the app to completing the alarm setup.

## Walkthrough: Mark creates a 6:00–6:25 AM alarm set

### Frame 1: Dashboard on app launch
<img width="393" height="852" alt="Dashboard creating a alarm" src="https://github.com/user-attachments/assets/b081c5c1-fa70-4bdb-944a-a9bbc1eadde6" />

Mark opens AlarmFlow. The dashboard is the app’s only management screen; it displays the start time, end time, and interval of the current alarm settings, with a “Create Alarm Set” button at the bottom. The displayed values (12:00 / 13:00 / every 2 minutes) are carried over from his last edit, so he doesn't need to reconfigure them from scratch. The "X" labeled “Delete Alarm” on the left removes the alarm set from the dashboard. You can also delete it by double-tapping the row. To adjust the alarm set for tomorrow morning’s schedule, Mark taps “Change Start Time.”

### Frame 2: Selecting the start time
<img width="393" height="852" alt="Add_ Select _Start time_ (1)" src="https://github.com/user-attachments/assets/558d9a0a-f0c8-4fcf-a825-c79715cfe392" />

The start time selection screen appears, displaying a scroll wheel for setting the hour and minute. The rest of the dashboard is dimmed so you can focus on the selection at hand. The top bar contains two control buttons. The “Remove Changes” button on the left discards all changes made on this selection screen and returns you to the dashboard, while the checkmark on the right saves them. Mark sets the hour wheel to 6, leaves the minutes at 00, and taps “Save.”

### Frame 3: Dashboard after saving start time
<img width="393" height="852" alt="Dashboard after saving start time" src="https://github.com/user-attachments/assets/1039b8de-b4f5-4956-b78c-e7ae3fe8c269" />

The dashboard appears, and the start time has been updated to 6:00. The end time and interval remain unchanged. Next, he taps "Change End Time.”

### Frame 4: Selecting the end time
<img width="393" height="852" alt="Add_ Select _End time_ (1)" src="https://github.com/user-attachments/assets/b30ed87e-1a15-4bf2-962d-b1e5085fa076" />

The end time selection screen appears with the same layout as the start time selection screen. This ensures consistency, so Mark doesn’t have to learn how to use it all over again. He sets the end time to 6:25 and taps “Save.”

### Frame 5: Dashboard after saving end time
<img width="393" height="852" alt="Dashboard after saving end time" src="https://github.com/user-attachments/assets/e185a7c6-164f-4d8d-aa22-e0b8fc1f6170" />

The dashboard shows a start time of 6:00 and an end time of 6:25. Since the interval is still set to “every 2 minutes” from Mark’s previous session, he taps “Change Interval” to adjust it.

### Frame 6: Selecting the interval
<img width="393" height="852" alt="Dashboard before setting interval time (1)" src="https://github.com/user-attachments/assets/614e721e-be12-4163-a14a-ad181feaf302" />

Instead of a scroll wheel, the interval selector displays a short list of preset options (1, 2, 3, 5 minutes, and additional options up to 60 minutes accessible by scrolling). Since the interval options are limited, it’s faster to scan through the list and tap an option than to use the wheel. Mark taps “5 minutes.”

### Frame 7: Dashboard after saving interval
<img width="393" height="852" alt="Dashboard after saving interval time" src="https://github.com/user-attachments/assets/bf97826a-fae3-4468-966a-c5431cf7212d" />

The dashboard currently displays “Start 6:00 / End 6:25 / Interval every 5 minutes.” Since all three required fields have been filled in, the “Create Alarm Set” button becomes active. Mark taps that button.

### Frame 8: Alarm set created
<img width="393" height="852" alt="Dashboard after creating alarm set" src="https://github.com/user-attachments/assets/00bfaf58-5176-4cf2-8243-e7d33da2faf2" />

The dashboard switches to a compact overview view showing the saved alarm settings (Start time: 6:00 / End time: 6:25 / Interval: 5 minutes) and an on/off toggle on the right. Here, Mark can enable or disable the entire set with a single tap. This addresses the latter part of his scenario, where he wants to avoid the hassle of tapping each remaining alarm one by one to silence them before boarding the train. Since only one alarm set is displayed on the dashboard in this walkthrough, only one toggle is shown; however, if there are additional alarm sets, they will appear as separate rows, each with its own toggle.