# Phase I: Analyzing Users, Competitors, and Initial Designs

## Introduction

Our product, Alarm Flow, addresses the problem of oversleeping and bad alarm habits that prevent users from waking up on time. Many users rely on multiple alarms or excessive snoozing of one alarm that can lead to rushed and stressed mornings. In this first sprint we focused on discovering the needs and behaviors of potential users as well as analyzed competing alarm applications to identify gaps in the current market. After evaluations, we will differentiate ourselves through a simplified structured sequence of clustered alarms. This phase focused on identifying pain points and turning those insights into clear design strategies that can position Alarm Flow in a successful place in the alarm app market.

## Methods

### Competitive Analysis
A competitive analysis was conducted to understand the strengths and weaknesses of existing products in the alarm market where AlarmFlow is entering, and to identify opportunities for differentiation. When selecting competitors, representative products were chosen from three categories to broadly cover products that target users are likely to actually use: mobile apps, physical devices, and smart devices. Specifically, the analysis covered four products: (1) Clock (iPhone standard alarm), (2) Dream Sky Compact Digital Alarm Clock (a low-priced physical alarm clock), (3) Hatch Restore 3 (a high-priced smart alarm device 2025 model), and (4) Alarmy (an alarm-specialized mobile app). For each product, we created a comparison grid based on five perspectives: “Strengths,” “Weaknesses,” “Quality Level (Low to High),” “Price,” and “Platform.” Evaluations were based on official websites, App Store reviews, and actual usage experiences.

### Heuristic Evaluation
A heuristic evaluation was conducted by the team of four members on the iPhone's standard alarm app “Clock,” a primary competitor of AlarmFlow. The purpose of the evaluation was to systematically identify usability issues in the existing alarm experience and pinpoint specific areas AlarmFlow should improve. We used Jakob Nielsen's 10 Usability Heuristics as evaluation criteria. For each heuristic, we scored it out of 10 points from the perspective of the user goal “Users set and manage multiple alarms to ensure they wake up in the morning,” and described the issues and their rationale. The 10 items are as follows: (1) Visibility of System Status, (2) Match Between the System and the Real World, (3) User Control and Freedom, (4) Consistency and Standards, (5) Error Prevention, (6) Recognition Rather than Recall, (7) Flexibility and Efficiency of Use, (8) Aesthetic and Minimalist Design, (9) Help Users Recognize, Diagnose, and Recover from Errors, (10) Help and Documentation.

<!-- 
competitive Analysis\
we are going into detail how we did this for our project -> how you arrived at the conclusion, and why we decided on which our main competitors were. how was it we judged the answer to each competitors (1 paragraph)\
MENTION HOW AND WHY WE CHOOSE THE COMPETITORS\

heuristic evolution\
good to list the 10 different lists, how many ppl preformed the evaluation "our team preformed a heuristic evolution (n = 4)", and describe which competitors we evaluated\    

!!! Describe research methods you used to discover new insights, which explains the purpose of each. Provide enough detail that someone would be able to faithfully reproduce your research. Only include research methods in here, not design documents/techniques/artifacts !!!
abc -->

## Findings

### Competitor Analysis Findings
1. **Clock (iPhone Standard Alarm)** - Free and pre-installed on iOS, featuring diverse alarm sounds and additional functions like world clock and stopwatch. However, its snooze function sometimes fails to operate as expected, and setting multiple alarms requires manual configuration. Quality was rated as moderate.
2. **Dream Sky Compact Digital Alarm Clock** - A simple, easy-to-set physical device, but lacks multiple alarm settings or special features, priced at around $20. Quality was rated low, failing to adequately meet the needs of digital-age users.
3. **Hatch Restore 3** - Highly customizable, offering sleep sounds, light functions, and multiple alarm settings, with high quality. However, its high price of $169.99, combined with the requirement for an app and subscription to use all features, creates a significant cost barrier.
4. **Alarmy** - Allows setting tasks like solving math problems or taking photos to stop the alarm, providing robust mechanisms to ensure waking up. Free to use with iOS and Android support. However, the alarm continues sounding until the task is completed, raising concerns about battery drain.
Overall, none of the existing competing products possessed the feature to “automatically generate multiple alarms by specifying start time, end time, and interval.”

### Heuristic Evaluation Findings
In the evaluation of the iPhone's standard alarm app “Clock,” the following major usability issues emerged from areas with particularly low scores out of 10 items.
* Flexibility and Efficiency of Use (4 / 10 points) — The most serious issue identified was the lack of a means to create or delete multiple alarms at once. Users need to manually set each alarm individually, which directly aligns with the core challenge AlarmFlow aims to solve.
* Help Users Recognize, Diagnose, and Recover from Errors (5 / 10 points) — There is no way to restore accidentally deleted alarms, lacking recovery options for user mistakes.
Help and Documentation (5 / 10 points) — The app contains almost no help guide, forcing users to rely on intuition or external sources.
* Error Prevention (6 / 10 points) — AM/PM confusion is common, and there are no warnings for duplicate alarms or confirmation prompts during deletion.
* User Control and Freedom (6 / 10 points) — While editing and deleting alarms is possible, there is no undo function for deletion, and batch operations for multiple alarms are unavailable, requiring individual actions for each.
* Recognition Rather Than Recall (6 / 10 points) — Times are displayed in the alarm list, but the default label remains “Alarm,” making it difficult to distinguish between alarms when many are set.

On the other hand, items scoring highly included Consistency and Standards (9 points), praised for its faithful adherence to iOS design principles and consistency, and Match Between the System and the Real World (8 points), commended for the intuitive time selection via the scroll wheel. Aesthetic and Minimalist Design (8 points) was noted for its clean, simple UI. But, as the number of alarms increases, the list becomes lengthy and harder to manage.

<!--
outcomes of the research, what was the raw data that we generated from the results.
outcomes of the research, what was the raw data that we generated from the results.

!!! For each research method, detail each of the findings to clarify new discoveries of users' needs !!!
-->


## Conclusions

Phase I prioritized an issue that we found for many users: the inability to wake up consistently. The goal became creating a reliable system that users can wake up to. Through our competitive analysis and heuristic evaluation, we found that alarm apps prioritize simplicity and familiarity to create an easier-to-use UI. In doing so, they trade efficiency, batch control, and error recovery, leaving users inadequately supported in creating their own system of alarms. This led us to reframe alarms as a structured wake-up flow rather than isolated alarms. Our personas and scenarios reflect users who need the simplicity of automating multiple alarms instead of setting each one individually. Our initial sketches and diagrams translate these discoveries into interface concepts that will be prototyped.

## Caveats

Places in our research that we couldn't replicate

* User Data: The team didn't get any user data, meaning we didn't interview anybody nor did we send out surveys, or usability testing with potential users who depend on alarm apps in their day to day lives. We drew from experiences and discussions as a group with the alarm apps we are familiar with. This saved us on time and money to come up with ideas that guided us through our research phase but we sacrificed real user data.

* Selecting Competitors: The team evaluated the iPhone's clock app as the main competitor due to popularity. We did not comprehensively analyze the market for competitors with a similar vision to ours, nor did we look at major alarm apps available on the app store. We also did not download any apps that require a subscription or any transaction of money, despite apps that potentially have similar features. As a result, the team could develop solutions in our app that are already addressed and solved for.

* heuristic evaluation: The UX team consists of college students pursing computer related degrees, and taking a Usability Engineering course. Its because of these preconceived ideas that we can overlook usability issues of being too tech savvy or rating certain elements of our competitors too highly because of our familiarity with the app. This could impact the accuracy of our evaluation.  