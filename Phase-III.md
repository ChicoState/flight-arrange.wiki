# Phase III: Usability Evaluation

## Introduction:

The focus of this phase is for the UX team to develop their UI design for Flight Arrange Assistance further and then conduct tests with users to get insights on how said design could be improved from there.

## Methods:

The user tests, to be clear, were the one method used in this phase. They had both formative and summative elements, as the actual Flight Arrange Assistance program is still in the middle of development and feedback would contribute to the direction of the project as a whole, but the UX team has also reached a milestone with this project and wanted to know how their work so far would be received.

[This protocol](https://github.com/user-attachments/files/27780430/CSCI.431W.Protocol.Flight.Arrange.pdf) was made and used for conducting the user tests. It has a user, after giving informed consent, answer possibly relevant questions about their background, perform/rate 2 different tasks on both [the UX team's prototypical Flight Arrange Assistance UI](https://www.figma.com/proto/MhBVfnn710cP5Dw7taJtBl/Prototype?node-id=1007-70&starting-point-node-id=1007%3A70&t=sk8cUkG2NoEonX5w-1) and the UI of the competing product Google Flights (one extra task was done for Flight Arrange Assistance as well), then answer some questions for debriefing, with the facilitator recording at least the general natures of responses to the questions and tasks as well as any numeric ratings. Note that the facilitator did also find the need to explicitly tell users to describe their thought processes, since it was originally supposed to be implied, but this was not initially clear to the users. Also note that while 6 users were originally recruited for the user tests, two did not turn up for them (n=4).

Below are some details on every question and task in this protocol.
- Background Question
  - "How would you describe your general demographic?" - This question did not expect any minimum amount of detail or sharing from the user, and was really just here to provide a very general context for the rest of the response. It did not end up influencing anything in this report's findings anyhow.
  - "What flight planning programs/services, if any, have you used before?" - This was here since answers from users might expose relevant preconceptions towards flight software. Nothing from it ultimately made to report findings either, though. 
  - "What flight planning software, if any, have you preferred to use?" - This was here for a similar reason to the question above it, just somewhat stronger. It, too, didn't reveal anything remarkable for findings here.
  - "How often have you gone on or otherwise planned flights?" - This would let us know the levels of interaction users had with the flight scene, and it did actually make it to summary in the findings.
  - "For what reasons, if applicable, have you gone on or otherwise planned flights?" - This could have elaborated on what the question above found; no trend, however, was seen in this particular question.
- Tasks
  - "You are in California, and are planning to meet a friend in Washington. Arrange a one-flight trip between the states, selecting the flight that has the best price." - This tested the user's basic ability to use each of the two user interfaces for flight planning at all.
  - "You are worried about inclement weather on the way to your friend’s place. Arrange contingency plans for taking the trip." - This tested how well the competitor's UI could address the notion of needing alternative flights already as well as how well the UI of Flight Arrange Assistance could do at that and perhaps improve upon conventional interfaces.
  - (Flight Arrange Assistance Only) "You want to keep your current plan around for future reference and adjustment. Store it, and then try and retrieve it." - This task was really just here to complete Flight Arrange Assistance's workflow and supplement the other tasks done for it. "Saving" does not really make sense for Google Flights.
- Debriefing Questions
  - "What did you prefer (if anything) about Google Flights?" - What is Flight Arrange Assistance not doing as well at as its competitor(s)? What do people in the project need to work on?
  - "What did you prefer (if anything) about Flight Arrange Assistance?" - What is Flight Arrange Assistance actually doing better at than its competitors right now? What should people in the project build on?
  - "What are some features that you think are missing from Flight Arrange Assistance?" - These could directly inform both the SE and UX team's direction in development, so it's good to ask the question.
  - "Does the way that alternative flights work make sense in Flight Arrange Assistance?" - How well does Flight Arrange Assistance execute on one of its own selling points? 
  - "Does the way that saving works make sense in Flight Arrange Assistance?" - How functional is this additional feature from Flight Arrange Assistance; might it not even be wanted?
  - "Are you confident that you could add a second flight onto your plan in Flight Arrange Assistance?" - Adding multiple routes after the first is not *directly* tested, but is close enough to adding the first that this question should suffice to address that. In drafts of the protocol it was addressed in the tasks, but this required more time per user test and a more complicated prototype, so that was dropped.

## Findings:

The groups of users that was tested turned out to be very low in terms of flight frequency. As expected, however, users managed to get through Task 1 with Google Flights. Some missed the one-way/bidirectional/etc. option, though, and one initially missed the search option; the former may have been partially due to vague wording with "one-flight". (Some may have also not chosen the cheapest flight, but this wasn't clearly recorded, unfortunately.) Users were generally more variable on how they tried to do the second task with Google Flights, which makes sense given that that's not exactly outlined in its interface.

With Flight Arrange Assistance, most of the users, during Task 1, unfortunately tried to enter a second route thinking it would be the first, and most also chose the wrong flight. Most had problems with adding more flights to their route in Task 2 as well, surprisingly, with two erroneously switching out the new flight with the old. While saving seemed extremely easy for the users to the point that it was often done even before Task 3, the rest of that task seemed to be more of an issue for them.

Summaries of *user-given* ratings from the tasks for each UI are shown below. Almost all were low (i.e good) in absolute terms, but relative differences show patterns better.

Google Flights
- Task 1
  - Difficulty (avg: 1.75, std: 0.5) - Difficulty was on the lower side.
  - Frustration (avg: 1.25, std: 0.5) - Frustration was lower in general.
- Task 2
  - Difficulty (avg: 2.25, std: ~1.2583) - Difficulty tended to vary.
  - Frustration (avg: 2, std: ~1.1547) - Frustration was generally middling.

Flight Arrange Assistance
- Task 1
  - Difficulty (avg: 2, std: ~1.4142) - Difficulty tended to vary quite a bit.
  - Frustration (avg: 2.75, std: ~1.7078) - Frustration was generally higher.
- Task 2
  - Difficulty (avg: 3.5, std: ~4.3589) - Difficulty's average and spread here was increased greatly by one user not being able to finish at all and giving 10, but looking at the numbers closely shows that difficulty here was otherwise rated very low.
  - Frustration (avg: 2, std: ~0.8165) - Frustration was generally middling.
- Task 3
  - Difficulty (avg: 1, std: 0) - Users all said they had the lowest difficulty possible, despite some encountering issues.
  - Frustration (avg: 1.75, std: 0.9574) - Frustration was generally slightly lower.

Things that the users liked more about Google Flights included a strong ability to search departures/destinations, strong filters for flights, strong direction to cheaper choices if desired, a column for the airline, strong selections for dates, generally manageable choice making, and the good feature set. Things that the users liked more about Flight Arrange Assistance included multi-flight selection, simplicity, the saving system, and cost ranges. Things that the users said Flight Arrange Assistance was missing (and needed) included filters, airlines, and auto-filling route ends (seen in Google Flights) as well as flight weather and the ability to link saved plans. Understanding of alternative flights in Flight Arrange Assistance was generally decent, that of saving was generally quite good, and confidence on being able to select a second flight in Flight Arrange Assistance was great around the board. 

Here is [the link](https://docs.google.com/spreadsheets/d/1CkkUQzL5Rzp_vYSyfzu_YMDZJHuZiCBgLn1HN5A2Jp8/edit?gid=0#gid=0) to all of the *de-identified* data that obtained here from user tests.

## Conclusions:

Neither interface performed perfectly. However, while user sentiment wasn't much worse overall for Flight Arrange Assistance (let alone really all that bad), the problems that the users actually encountered in it do need a remedy. One thing that could help is changing the home page into its own menu, with the selection to begin a plan going to the second page with no flights input. This would reflect the users' apparent mental models of inputting flights better, and allow the home screen to do other things without necessarily needing a hamburger menu. Changes to the flight setting menu could be made too, including putting the number of currently selected flights for a route onto it as well so that the user can know if they are are actually adding flights when they are selecting more after one, and possibly using color to show optimal and sub-optimal values on the table for each column. Lastly, changing the "Back" and "Edit" options to "Go to Plan" and "Select" respectively as well as showing what saved plan is currently selected (which would initially be the one that was just saved) would likely improve the process of loading. Flight Arrange Assistance could also indeed stand to gain things that the debriefing discussed, especially those filtering/searching abilities as well as the aforementioned columns and save linking.

Things about Flight Arrange Assistance that likely should *not* be changed would include its general philosophy - particularly as it pertains to selecting multiple flights - as well the other aspects of saving plans.

## Caveats:

Several things should be kept in mind when evaluating these results. First off, both the UX team who did this research and the users who participated in it were undergraduate Computer Science college students in the same class, so imperfections in the respective execution and applicability are to be expected. Secondly, the prototype's interface was decreased somewhat from what was actually envisioned for it due to both time constraints and the limitations of Figma, the tool used to make it, with things including a low available flight count and static options being present. Third is that the protocol, as mentioned in previous sections, did have some flaws and could be improved, with the ambiguity for what the user was supposed to do in the tasks as well as how exactly the facilitator was supposed to best record results being the most relevant ones for this section. Fourth, and possibly a consequence of the previous, would be the somewhat inconsistent recording of the non-quantitative data - particularly the Yes/No answers on users being able to finish a given task. Fifth and final would be the sample size; 6 users was already modest, but with just 4 users having actually participated in this study, one would not be blamed for seeing the results here as kind of narrow in scope.