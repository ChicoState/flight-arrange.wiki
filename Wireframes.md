# Wireframes

## Panels

<img width="720" height="512" alt="Main-1" src="https://github.com/user-attachments/assets/0c9b8b0e-c426-490b-9b34-3804a5788a1a" />

<img width="720" height="512" alt="Main-2" src="https://github.com/user-attachments/assets/82ddeafe-8cf3-4930-9a7a-a40eaaee5852" />

<img width="720" height="512" alt="Selector" src="https://github.com/user-attachments/assets/94557624-fe04-449f-98b0-552fde7fd31b" />

<img width="720" height="512" alt="Saved" src="https://github.com/user-attachments/assets/3b26df1f-2dbf-401b-9907-ed9597a97556" />

<img width="310" height="512" alt="Hamburger Menu" src="https://github.com/user-attachments/assets/894c295e-06a9-4c04-8050-c88ed4bcd573" />

## Explanation

Upon entering the website, the user would start at the home page, which is depicted in the first image. Upon filling the input for one of the connections they would like to cover, and then clicking enter, the user would be taken to the screen depicted in the second image. This is really just the first page but with the input connection acknowledged and the splash image shrunken to leave room. The price range here would be between all possible ("Poss.:") flights that could meet this connection. Any additional connections that the user adds for this particular trip will also be depicted here, resulting in a list, which, if large enough, could scroll.

Note that actually completing an input connection requires a subsequent selection of *mutually exclusive* flights that could fulfill it in the particular way that this particular user would want it to be fulfilled, each of which acts as one option with which to make the connection. Before this, "Options Found" is listed as zero (which makes it red, as opposed to less alarming colors for more options having been selected). As long as any specified connection has zero for "Options Found", saving is disabled. If a particular connection is not actually desired, the user may click the "Remove" button for it, which, with the current state described above, would take them back to the initial home page.

To actually add flight options to a connection, the user would click on the "Add/Del Flights" button for it, which would take them to the page shown in the third image down. In this page, the user would choose flights that they see as viable ways to make that particular connection. Once they have clicked to set those as saved, they would then click the button at the bottom of the page in order to return to the previous page, but with the connection they set flights for now having "Options Found" incremented accordingly, and its price range changed to be between the flights selected for it ("Sel.:"). (They can also remove flights for a connection in this way if they have second thoughts, decrementing this count as a result.)

Once at least one connection has been specified, and each connection has at least one flight option specified, the save button may be clicked, saving this particular trip. This takes the user to the page represented by the fourth image down, which shows the trip(s) that they have saved. The button at the bottom will take them back to the initial home page, while clicking any of the entries will put the user into the second image's page but with the details of the selected trip loaded. The latter allows a saved trip to be either viewed or edited and then re-saved.

By clicking the hamburger menu icon in any page, the user can access an overlay that is shown here in the bottom image. This menu allows them to access the home page (essentially resetting the interaction) or the saved flights page. They may also click on settings or help. (Neither of these last two ended up being included in the wireframes, but are not necessarily within the scope of the actual program anyways.) If the saved flights page is accessed from this menu, the bottom button will return to the state as it was when the hamburger menu was accessed, rather than just the home page.