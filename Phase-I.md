# Phase I: Analyzing Users, Competitors, and Initial Designs

## Introduction

As mentioned before, the objective for Flight Arrange Assistance is to make an application that can plan a number of options for every flight the user wants to take. To better fulfill this, we would want to have some informed basis for the direction that development should take.

## Methods

Multiple avenues were taken in gathering knowledge to help this project along. These include a competitive analysis, a heuristic evaluation, and the creation of personas as well as scenarios.

For our competitive analysis, we looked at three credible competitors of Flight Arrange Assistance that were found in an online search. They are listed as follows.
* Google Flights
* Flight Connections
* ByAir

Each of these then had five aspects - shown below - analyzed via researcher interaction.
* Strengths - What do they do well?
* Weaknesses - What do they not do so well?
* Quality - How good is their product overall?
* Cost - What does one need to pay in order to (fully) use the product?
* Platform - What devices does their product support?
The idea was to try and find gaps in these competitors that Flight Arrange Assistance may be able to fill. Such things could be good to have in mind as we work on our product.

For the heuristic evaluation, Flight Connections was selected from the three aforementioned competitors as the product to be reviewed. Jakob Nielsen's 10 Usability Heuristics, all originally presented by him [here](https://www.nngroup.com/articles/ten-usability-heuristics/), were intended to be the ones used for said review. However, a couple did get rather misinterpreted for the actual review: #2 was misinterpreted as a match-up between what action was really being performed and the system state/presentation, rather than the simple matching-up of software aspects to common knowledge or things the user could otherwise be expected to know; while #6 was misinterpreted as system recognition/recall rather than that of the user, which also made its evaluation somewhat odd to do. All in all, the purpose of this evaluation was similar to that of the competitive analysis, but the competitive analysis was less in-depth, and had more of a general focus.

Regarding our personas and scenarios, four of each were made, with the former mapping one-to-one against the latter. The details for the personas were made to include their names, stock photos found online to represent them, their personal backgrounds, their general (high-level) routines, and their overall values/goals/interests. They were each intended to represent one quite broad demographic of person that we thought could show interest in our product, and every scenario was essentially designed for their corresponding persona based on what that persona might want to do, as well as what could pose an obstacle to doing that. The needs of the personas in these scenarios would reflect features that we would want our program to include; indeed, in making personas and scenarios, the point was to try and ground our viewpoint of what our product might require in realism.

## Findings

For the competitive analysis, we can summarize the three competitors we looked at as follows below.
* Google Flights - Being a product of Google, it benefits from the company's resource, but simultaneously is also just one of many products that Google has to provide their resources to. Its interface is perhaps not the best, too, and it doesn't seem to have any especial focus on planning more than one possibility for a given flight.
* Flight Connections seems to have a solid interface and a good reputation going for it. It does also seems to lack a strong gearing toward saving >1 option per flight, though, and the free version does seem quite stripped-down.
* ByAir is rich in features, including the ability to make up for cancellations and track cancellations as well as delays, but doesn't seem to have the greatest interface for all of them. 
* All three...
  * ...were considered "High" in quality.
  * ...are at least partially free. (Only Google Flights is fully unpaid.)
  * ...support mobile devices. (ByAir seems to be the only one that doesn't have a web option.)


During our heuristic evaluation we looked at Google Flights and gave them the following ratings:



* Visibility of System Status: 7/10

* Match between system and the real world: 9/10

* User control and freedom: 8/10

* Consistency and standards: 6/10

* Error prevention: 9/10

* Recognition rather than recall: 8/10

* Flexibility and efficiency of use: 7/10

* Aesthetic and minimalist design: 3/10

* Help users recognize, diagnose, and recover from errors: 9/10

* Help and documentation: 9/10



  Google Flights generally does well in most categories of our heuristic evaluation, they are especially adept at handling errors. From the get go it’s difficult to make an incorrect input, if the user puts in incomplete information they’re often discretely guided to complete it and when the input is completely invalid Google Flights clearly shows what the problem is. There is also a thorough, easily accessible ‘help’ page complete with a search bar to look up any specific issues that one may have. Where Google Flights falters is its layout, it is extremely cluttered which can be overwhelming and in some places input can cause unexpected results. Although Google Flights is appropriate for general flights the specific niche of preventing/circumventing cancelled flights was not explored by any of the competitors we found.


The created personas and their scenarios are featured in the [Personas and Scenarios](/Personas-and-Scenarios) page of the wiki, and can be seen there.

## Conclusions

    Throughout our methods in the first phase we’ve found a few factors that could be implemented in the UX design. Through the personas we envisioned; beyond the average flyer who would simply desire a secure flight; we envisioned many users who would have a destination in which their arrival is time-sensitive. These would be events such as weddings or work meetings where a reliable flight is essential. We also envisioned people who would like peace of mind during situations that could impact their flights, such as bad weather.  Our heuristic evaluations highlighted that although our competitor dealt with errors well, the aesthetic and clarity of their applications could lead to some confusion on the users end.  We also found that the specific niche of a flight app focusing on cancelled flights has not been fully explored. Applying these findings to Flight Arrange, an uncluttered, clean interface with a focus on preventing/finding alternative routes for cancelled flights is recommended. At the same time, the design should take inspiration from how Google Flights' handles errors, with good guidance when inputs are incomplete/invalid so issues can be corrected without confusion.

## Caveats

  The main limitation of our methods is the lack of any real user data, the data gotten from the personas and heuristic evaluations derive from our analytical view of competitors and the groups we imagine Flight Arrange could benefit, however this is limited by our own assumptions and perspectives rather than actual known user experience.  Another issue is the lack of experience we have in flight. We're familiar with how flying works, however it’s possible that a more expert perspective could envision unexpected populations that would benefit from our application or see faults in our competitors that are not obvious to the layman. 