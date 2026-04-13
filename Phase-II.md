# Phase II: Refining interaction and designing wireframes

## Introduction



## Methods
We conducted two research methods in this phase. Their respective objectives, subject selection, and implementation details are as follows.

### Cognitive Walkthrough
A cognitive walkthrough is a method in which an external evaluator traces each step a user takes to achieve a scenario-based goal, thereby verifying whether the interface is easy for first-time users to learn. In this project, the walkthrough was conducted on an initial design proposal based on the Phase I sketches. The target sketch featured a home screen with a list of alarms and a "+" button; the flow involved tapping "+" to sequentially select Start Time, End Time, and Interval, and finally confirming the settings.

The evaluators were four undergraduate students (n=4) enrolled in the Usability Engineering course who were not involved in this project. Each evaluator selected one persona and scenario pair from our Phase I Personas and Scenarios and traced the steps required to achieve that goal on the sketch. The selections were:

* Jesse Dalton — Mark Miller / "Quick setup and Turn off remaining alarms"
* Zachariah Foelster — Mark Miller / "Quick setup and Turn off remaining alarms"
* Kenai Toledo — Mark Miller / "Quick setup and Turn off remaining alarms"
* Joshua Gonzalez — Jane Doe / "Jane finds herself snoozing alarms"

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
All four evaluators were able to complete the assigned scenario goal, creating an alarm set, and in Mark Miller's scenarios, also turning off the remaining alarms. However, the walkthroughs surfaced several concerns and confirmed several strengths along the way. The findings are organized below by the step in the flow at which they emerged.

**Entering the alarm creation flow from the home screen.** Three of the four evaluators (Jesse, Zachariah, and Kenai) raised concerns about the "+" button on the home screen. Jesse noted that the user "would arrive at this option" but described it as "a little vague," and Zachariah described the button as looking like "a separate menu" that was momentarily confusing. Kenai observed that users would tap it because it was "the only clickable thing on the screen" rather than because its purpose was clear. All four evaluators, however, agreed that once the button was tapped, the appearance of the Start Time selection screen made it clear that progress was being made. In other words, the discoverability of the entry point was weak, but the feedback after the action was sufficient.

**Selecting Start Time and End Time.** Evaluators consistently praised the scroll wheel for time selection as familiar and intuitive from other alarm apps. Jesse and Joshua both noted that the summary at the bottom of the selection screen, which updated in response to the wheel, gave them confidence that they were making progress. The End Time screen reused the same layout as the Start Time screen, and all evaluators reported that this consistency made the second selection effortless to perform.

The main concern at this step came from Jesse, who was unsure whether the "X" button at the top of the selection screen would cancel only the current selection or abort the entire alarm creation flow. Joshua separately commented that he expected to see a back button in case he made a mistake selecting a time. Both concerns point to ambiguity about how to recover from input errors.

**Selecting Interval.** Two of the four evaluators (Zachariah and Kenai) reported confusion about the meaning of the term "interval." Zachariah explicitly questioned how it differed from a traditional snooze function, and Kenai predicted that Mark would not understand the term. The other two evaluators did not flag this as a problem. The interval selection UI itself (a list of preset values) drew no negative comments.

**Completing the flow and using the on/off toggle.** Jesse pointed out that while the on/off toggle on the completed alarm set was easy to recognize, the wireframe did not show what would happen visually when it was tapped, leaving the state-change feedback undefined. The other evaluators reached the end of their scenarios without raising concerns at this step.

**Overall.** The most important finding is that all four evaluators successfully completed their assigned scenario goal despite the concerns above. The flow as a whole is learnable for first-time users, and the consistency of the selection screens, the familiarity of the scroll wheel, and the live-updating summary were repeatedly cited as strengths.

### Informal Feedback Findings
The 11 responses fall into two groups based on the question asked.

**Dislikes about current alarms (5 responses).** Respondents reported that they have to manually turn off each alarm one by one, that their alarm volume does not increase over time, that the snooze button is too easy to press while half-asleep, that they want their alarms to stop on their own when their hands are occupied (for example, while cooking), and that they want a cooking-style interval timer that waits for user input before starting the next interval.

**Requested features (6 responses).** Respondents asked for a single toggle to turn off all alarms in a flow, the ability to assign different sounds to each alarm in a sequence, day-of-week settings per alarm, the ability to specify whether an alarm rings once or multiple times, relative time alarms (e.x, "in 7 minutes"), and a larger UI.

**Mapping the responses to AlarmFlow's scope.** Comparing these responses against the core value defined in Phase I; fast creation of multiple alarms to help users wake up reliably — three groupings emerge:

* *Already addressed by AlarmFlow.* The complaint about manually turning off each alarm and the request for a single toggle to disable a full set both align directly with Mark Miller's scenario and are addressed by the on/off toggle on the dashboard (Frame 8). The complaint about the snooze button being too easy to press echoes the concern central to Dom Grady's scenario. These responses serve as external validation that the problems AlarmFlow targets are real and shared by users beyond the project team.
* *Out of scope for AlarmFlow.* Relative-time alarms, cooking interval timers, hands-free auto-stop, and larger UI requests fall outside AlarmFlow's defined use case of waking up in the morning. Relative timers and cooking workflows belong to a different product category (timer apps), and accessibility features such as larger UI elements, while important, were not prioritized for the initial implementation.
* *Candidates for future expansion.* Per-alarm sound customization, day-of-week settings, and ring-count specification are compatible with AlarmFlow's core mechanic and could be added in a later phase without disrupting the start/end/interval workflow.

**Role of Informal Feedback in this phase.** The informal feedback did not directly motivate new design changes in Phase II. However, it served two important purposes: it validated that the user concerns underlying our existing personas — particularly Mark's batch turn-off problem and Dom's snooze problem — are shared by users outside the project, and it gave us an explicit basis for scoping certain feature requests in or out of AlarmFlow's mission.


## Conclusions



## Caveats
