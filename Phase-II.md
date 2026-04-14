# Phase II: Refining Interaction and Designing Wireframes

## Introduction

## Methods

One of the avenues of research that the UX (User Experience) team underwent was a cognitive walkthrough. For this, exactly three people (non-users) from outside the team simulated the [Kaylee - Wedding](../Personas-and-Scenarios/#kaylee---wedding) user scenario with a work-in-progress version of the wireframe that was nevertheless finished enough to seemingly support the scenario's use case. Each tester was tasked with answering the two Spencer Questions, listed below, for every step of their interaction.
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

The wireframes as of the making of this page, along with an explanation of how the pages these wireframes outline would be connected, are shared below.

<img width="720" height="512" alt="Main-1" src="https://github.com/user-attachments/assets/0c9b8b0e-c426-490b-9b34-3804a5788a1a" />

<img width="720" height="512" alt="Main-2" src="https://github.com/user-attachments/assets/82ddeafe-8cf3-4930-9a7a-a40eaaee5852" />

<img width="720" height="512" alt="Selector" src="https://github.com/user-attachments/assets/94557624-fe04-449f-98b0-552fde7fd31b" />

<img width="720" height="512" alt="Saved" src="https://github.com/user-attachments/assets/3b26df1f-2dbf-401b-9907-ed9597a97556" />

<img width="310" height="512" alt="Hamburger Menu" src="https://github.com/user-attachments/assets/894c295e-06a9-4c04-8050-c88ed4bcd573" />

Upon entering the website, the user would start at the home page, which is depicted in the first image. Upon filling the input for one of the connections they would like to cover, and then clicking enter, the user would be taken to the screen depicted in the second image. This is really just the first page but with the input connection acknowledged and the splash image shrunken to leave room. Any additional connections that the user adds for this particular trip will also be depicted here, resulting in a list, which, if large enough, could scroll.

Note that actually completing an input connection requires a subsequent selection of *mutually exclusive* flights that could fulfill it in the particular way that this particular user would want it to be fulfilled, each of which acts as one option with which to make the connection. Before this, "Options Found" is listed as zero (which makes it red, as opposed to less alarming colors for more options having been selected). As long as any specified connection has zero for "Options Found", saving is disabled. If a particular connection is not actually desired, the user may click the "Remove" button for it, which, with the current state described above, would take them back to the initial home page.

To actually add flight options to a connection, the user would click on the "Add/Del Flights" button for it, which would take them to the page shown in the third image down. In this page, the user would choose flights that they see as viable ways to make that particular connection. Once they have clicked to set those as saved, they would then click the button at the bottom of the page in order to return to the previous page, but with the connection they set flights for now having "Options Found" incremented accordingly. (They can also remove flights for a connection in this way if they have second thoughts, decrementing this count as a result.)

Once at least one connection has been specified, and each connection has at least one flight option specified, the save button may be clicked, saving this particular trip. This takes the user to the page represented by the fourth image down, which shows the trip(s) that they have saved. The button at the bottom will take them back to the initial home page, while clicking any of the entries will put the user into the second image's page but with the details of the selected trip loaded. The latter allows a saved trip to be either viewed or edited and then re-saved.

By clicking the hamburger menu icon in any page, the user can access an overlay that is shown here in the bottom image. This menu allows them to access the home page (essentially resetting the interaction) or the saved flights page. They may also click on settings or help. (Neither of these last two ended up being included in the wireframes, but are not necessarily within the scope of the actual program anyways.) If the saved flights page is accessed from this menu, the bottom button will return to the state as it was when the hamburger menu was accessed, rather than just the home page.

## Caveats

The methods described here previously did have multiple limitations. One between both of them is that the UX team responsible was/is a very small one consisting of just college students in the process of learning basic UX design. The external testers for cognitive walkthrough were of this same ilk, and their levels of adherence to their instructions varied. Neither the SE team nor the demo audience could be considered experienced professionals either, and the demo audience feedback also likely doesn't reflect what actual users would think 1:1. The consulted informal feedback notes were quite terse, too.