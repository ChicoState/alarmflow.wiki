# Phase II: Refining interaction and designing wireframes

## Introduction

The findings from Phase I highlighted the users having to manually manage multiple alarms, a usability gap that is present in existing alarm apps. So the team's last focus headed in the direction of building a good UI an app that gives more control to the user. Phase II wanted to create easy learnability by refining the design this was based on user-centered feedback. Conducting Cognitive Walkthroughs through evaluators and by gathering Informal Feedback from a classroom of undergraduate students. Taking the findings with the user goal in mind helped guide the development of wireframes, discovering usability issues, and verify effective design assumptions.

## Methods
We conducted two research methods in this phase. Their respective objectives, subject selection, and implementation details are as follows.

### Cognitive Walkthrough
A cognitive walkthrough is a method in which an external evaluator traces each step a user takes to achieve a scenario-based goal, thereby verifying whether the interface is easy for first-time users to learn. In this project, the walkthrough was conducted on an initial design proposal based on the Phase I sketches. The target sketch featured a home screen with a list of alarms and a "+" button; the flow involved tapping "+" to sequentially select Start Time, End Time, and Interval, and finally confirming the settings.

The evaluators were four undergraduate students (n=4) enrolled in the Usability Engineering course who were not involved in this project. Each evaluator selected one persona and scenario pair from our Phase I Personas and Scenarios and traced the steps required to achieve that goal on the sketch. The selections were:

* Jesse Dalton - Mark Miller / "Quick setup and Turn off remaining alarms"
* Zachariah Foelster - Mark Miller / "Quick setup and Turn off remaining alarms"
* Kenai Toledo - Mark Miller / "Quick setup and Turn off remaining alarms"
* Joshua Gonzalez - Jane Doe / "Jane finds herself snoozing alarms"

For each step, the evaluators answered the following two questions:

* Will the user know what to do at this step?
* If the user does the right thing, will the user know that they did the right thing and is making progress toward the goal?

Each evaluator completed the walkthrough independently and submitted a written document, which the UX team then collected and compared. The personas and scenarios used are documented in the "Personas and Scenarios" wiki page, and the cognitive walkthrough protocol follows the course's Cognitive Walkthrough assignment.

### Informal Feedback
Informal Feedback is a method designed to gather candid feedback about an app from users who closely resemble the target audience. In this phase, the Software Engineering team conducted a demo of the in-progress AlarmFlow app during a class session, and the UX team collected feedback from the undergraduate software engineering students who watched the demo.

The two questions posed during the demo were:

* What do you dislike about your current alarm?
* What features would you add?

Respondents were undergraduate students enrolled in a Software Engineering course who were not involved in this project. A total of 11 responses were collected (n=11 responses; 5 to the first question and 6 to the second). Because the same student may have answered both questions, these are counted as total responses rather than unique respondents.

The purpose of the Informal Feedback was to partially address the "lack of user data" noted in the Phase I Caveats and to verify whether the existing personas and scenarios align with the actual concerns of users outside the project team. The detailed protocol for gathering informal feedback is documented in the SE team's demo records and the course's Informal Feedback assignment sheet.

## Findings

### Cognitive Walkthrough Findings
All four evaluators were able to complete the assigned scenario objectives, namely setting an alarm and, in Mark Miller's scenario, turning off all remaining alarms in bulk. However, both concerns and positive feedback emerged at each step. The key findings are summarized below in the order of the workflow steps.

**Regarding the transition from the home screen to the creation flow:**

Three of the four evaluators (Jesse, Zachariah, and Kenai) expressed concerns about the "+" button on the home screen. While Jesse noted that users could find the button, he described it as "a bit ambiguous." Zachariah stated that the "+" button "looked like a separate menu" and caused momentary confusion. Kenai pointed out that users tap this button "because it's the only clickable element on the screen," not because its purpose is clear. On the other hand, all four respondents indicated that seeing the Start Time selection screen appear after tapping the button lets them know they're making progress. In other words, while there is a weakness in the discoverability of the entry point, the structure shows that post-action feedback is functioning adequately.

**Regarding the selection of Start Time and End Time:** 

The evaluators consistently rated the scroll wheel for time selection as intuitive, noting that they were familiar with it from other alarm apps. Both Jesse and Joshua stated that the behavior of the summary at the bottom of the selection screen updating in sync with the wheel's movement helped them feel a sense of progress. The End Time screen reuses the same layout as the Start Time screen, and all evaluators reported that this consistency made the second selection easy to perform.

The main concern raised during this step came from Jesse, who noted that it was unclear whether the "X" button at the top of the selection screen canceled only the current selection or terminated the entire alarm creation flow. Joshua also commented separately that he would have liked a button to go back in case he made a mistake selecting the time. Both of these points indicate that the method for recovering from input errors is ambiguous.

**Regarding interval selection:** 

Two of the four participants (Zachariah and Kenai) reported confusion about the meaning of the term "interval." Zachariah explicitly asked how this differed from the traditional snooze function, and Kenai predicted that Mark would not understand the term. The remaining two did not raise this as an issue. There were no negative comments regarding the UI for selecting the interval itself (the list format of preset values).

**Regarding flow completion and toggle operations:** 

Jesse pointed out that while the ON/OFF toggle on the alarm set after creation is easy to recognize, the wireframe does not show what happens visually when tapped, leaving the feedback for state changes undefined. The other evaluators completed the scenario without expressing any concerns about this step.

**Overall:** 

The most significant finding is that, despite the concerns mentioned above, all four participants were able to complete the objectives of their assigned scenarios. The overall flow was structured in a way that was learnable even for first-time users, and aspects such as the consistency of the selection screens, the intuitive use of the scroll wheel, and the real-time updates of the summary were repeatedly cited as strengths.

### Informal Feedback Findings
The 11 responses received can be categorized into two groups based on the content of the questions.

**Complaints about the current alarm (5 responses):** 

Respondents expressed dissatisfaction with having to manually turn off multiple alarms one by one, the alarm volume not increasing over time, the snooze button being too easy to press even when half-asleep, wanting the alarm to stop automatically when their hands are occupied (e.g., while cooking), and wanting a feature to manually start the next interval when using the app as a cooking interval timer.

**Desired Features (6 entries):** 

Respondents requested features such as the ability to turn off all alarms in a flow with a single toggle, the ability to assign different sounds to each alarm in a sequence, day-of-the-week settings for each alarm, the option to specify whether an alarm rings once or multiple times, setting alarms based on relative time (e.g., "7 minutes from now"), and a larger UI.

**Correlation between the responses and AlarmFlow's scope:** 

When these responses are evaluated against AlarmFlow's core value defined in Phase I, namely, "to quickly create multiple alarms and help users wake up reliably," they can be organized into three groups.

First, there are suggestions that AlarmFlow already addresses. The requests regarding "the hassle of manually turning off multiple alarms" and "wanting to turn off the entire flow with a single toggle" both directly correspond to Mark Miller's scenario and are implemented via the toggle on the dashboard (Frame 8). The complaint that "the snooze button is too easy to press" aligns with the central issue in Dom Grady's scenario. These responses serve as external validation, confirming that the problems AlarmFlow aims to solve are real challenges shared by users outside the project.

Second, there are suggestions that fall outside the scope of AlarmFlow. Requests for alarms based on relative time, cooking interval timers, hands-free auto-stop, and a larger UI fall outside the scope of the "waking up in the morning" use case defined by AlarmFlow. Relative timers and cooking workflows belong to a different product category (timer apps), and while accessibility features like UI size are important, they were not included in the implementation priorities.

Third, there are suggestions that could be candidates for future expansion. Settings for individual alarm sounds, day-of-the-week settings, and specifying the number of times an alarm sounds are features that can be added in later phases, provided they do not compromise AlarmFlow's core functionality (batch generation based on start/end/interval).

**The Role of Informal Feedback in This Phase:**  

The responses obtained from Informal Feedback did not directly lead to design changes in this phase. However, they served two important purposes. First, the responses confirmed that the issues faced by existing personas, specifically Mark's "batch off" problem and Dom's "snooze" problem, were also shared by users outside the project. Second, they provided explicit justification for drawing the line between which feature requests should be included within AlarmFlow's mission and which should not.



## Conclusions

Our primary goal of managing multiple alarms identified in Phase I validates our discoveries, as the results from Cognitive Walkthroughs proved the flow the app is intuitive. The evaluators successfully completed their assigned scenario's task on their own. Showing how first time users could easily be able to manage to create a bundle of alarms. That being said usability issues were identified, that suggest moderate design revisions. For example we had a "+" icon that some users described ambiguous meaning the team should focus on clearer affordances especially as a Primary Button. Other revisions should also be made about the like terminology of buttons like "interval" that should better a user's mental models, and a lack of recovering deleted alarms should be taken into account.


## Caveats

There were limitations when the group faced when interpreting the findings. During the Cognitive Walkthrough each evaluator was an undergraduate student that is taking a usability engineering course. Our groups takes into consideration that there may be a bias due to a high familiarity and experience with interfaces. The results of having fewer usability issues not may not be reflective of the general public's interaction.

Similarly the findings of the Informal Feedback was collected from a class of undergraduate software engineering students, and does not represent the diversity of potential users. Potentially making the feedback arrow sighted as the needs and behaviors this demographic may differ from users in our targeted demographic.

Additionally, the Cognitive Walkthrough was conducted on sketches rather than a fully interactive prototype. This limits the ability to evaluate dynamic behaviors such as animations, transitions, and real-time system feedback, which may impact usability in a real implementation.

Finally, the informal nature of the feedback collection means that responses were limited in depth and consistency, and not all participants answered both questions. Future work should include more structured user testing methods, such as usability testing with interactive prototypes and a broader participant pool, to validate and expand upon these findings.