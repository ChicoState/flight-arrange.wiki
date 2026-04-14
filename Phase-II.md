# Phase II: Refining Interaction and Designing Wireframes

## Introduction

For Phase II, the UX team progressed the designs that were begun in Phase I and gathered additional information relevant to said designs.

## Methods

One of the avenues of research that the UX (User Experience) team underwent was a cognitive walkthrough. For this, exactly three people (non-users) from outside the team simulated the [Kaylee - Wedding](./Personas-and-Scenarios/#kaylee---wedding) user scenario with a work-in-progress version of the wireframe that was nevertheless finished enough to seemingly support the scenario's use case. Each tester was tasked with answering the two Spencer Questions, listed below, for every step of their interaction.
* "Will users know what to do at this step?"
* "If the user did the right thing, will the user know that they did the right thing and is making progress toward the goal?"

The UX team also looked at notes from the SE (Software Engineering) team regarding informal feedback towards an early demo of the software that the SE team did around the end of Phase I. The feedback was solicited with the question topics below, and the demo's audience, which consisted of a grouping of several peers (i.e. other pre-Bachelor's degree SE students), provided it.
1. What does one want to know when "looking for flights"?
2. "What do people want different" from that which is available right now?

## Findings

The cognitive walkthrough revealed the following potential issues with the team's initial work-in-progress design.
* The interface did not strongly communicate that the user is supposed to enter their desired connections and *then* add flights for each of them separately, as opposed to simply adding vague connection choices as monoliths and possibly confirming those.
* It also did not make it clear that every flight chosen for a given connection is *mutually exclusive*, added as one possible plan for actually flying that connection.
* Some information/guidance was left out on the connection flight selection page, including the time of day of departure/arrival.
* Ways to remove connections, remove flights for a connection, or modify a save also were not present or were not indicated well.

Meanwhile, the UX team saw the following in the informal feedback.
* To Question 1:
  * "Checked Bags"
  * Plane Occupancy
  * Flight's Success Rate (Possibly Per Airline)
* To Question 2:
  * Clean Interface
  * Only Legitimate Entries
  * Transparent Cost Breakdowns
  * Allowance of Bring-Alongs ("Bags + Pets")
  * "Comparing Flights at Different Times"
  * "VPN to Get Around Geo-Dependent Pricings"
  * Knowing When a Flight is Missed + Alternatives

## Conclusions

The results of the cognitive walkthrough did very much illuminate how unusual our interface really is in the realm of flight planning apps, and that a good amount of care would need to be put into communicating the designers' intentions. The informal feedback, on the other hand, was valuable in that it did provide some feature ideas for us that may not have been considered otherwise, such as that of the VPN as well as the one for being able to see which flights supported bringing pets.

As the culmination of Phase II, the UX team worked on a set of wireframe panels that would represent the intended design plan for the software going forward.

The cognitive walkthrough influenced the wireframe in the following ways.
* Ways to delete connections and saves as well as remove flights from a connection were incorporated.
* A line of instruction was added to the flight selection page to guide the user better.
* Times were made sure to be accurately described in both connections and selectable flights.
* Labels were made more clear in general.
* The number for options found is now colored red whenever 0 flights are specified for a connection, with the color then changing to a less alerting one with flights added, as a way of telling a user adding a connection that they now need to actually complete it with particular flight options.
* Cost ranges are now shown for each connection. The ranges are between all flights if none are currently selected, and between selected flights otherwise.

The wireframes themselves (as of the time of making this page) along with an explanation of how the pages these wireframes outline would be connected together can both be seen [here](./Wireframes).

## Caveats

The methods described here previously did have multiple limitations. One between both of them is that the UX team responsible was/is a very small one consisting of just college students in the process of learning basic UX design. The external testers for cognitive walkthrough were of this same ilk, and their levels of adherence to their instructions varied. Neither the SE team nor the demo audience could be considered experienced professionals either, and the demo audience feedback also likely doesn't reflect what actual users would think 1:1. The consulted informal feedback notes were quite terse, too.