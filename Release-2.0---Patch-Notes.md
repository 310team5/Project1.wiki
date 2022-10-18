# Patch notes - Release 2.0
## New features:
Calendar: Calendar for users to view inside the app, to help with long term time management. Author - Kian, 16/10/22. Patched on 18/10/22 to allow users to add dated events. 

Study Tips: New study tips page, providing users with recommended study music playlists (hyperlinked), general study tips (can be updated using database), and cafe recommendations (hard-coded for now). Author - Eric, 13/10/22

Lecture Player: Lecture Player is a way that users can display their lecture content above the My_Study application, this lets users watch lectures while taking their notes all through the app. Users can load in a lecture file from their own computer to watch using the file picker which is prompted upon clicking the lecture button in app. Author - Skylar, 17/20/22. Patched on 18/10/22 to add button to dashboard for access.

View Notes: Allow users to save notes specifically for different subjects/topics and view these from the notes page. Author - Daniel, 18/10/22

Pop up Timer: Users can now make notes or ToDo lists when they use the pomodoro study strategy timer by popping out the timer in another screen. - Daniel 12/10/2022


## Refactored elements:
To-Do page: Refactored the delete button to delete all items instead of only deleting the tasks marked as done. This is more intuitive for users and resolves the fact that there was no way to delete tasks marked as "to do" or "doing". Author - Rachel, 18/10/22

CSS Color Constants: Added global variables for all the colors in the stylesheets. This minimizes css duplication and promotes maintainability - these constant colors now only need to be changes once, in the global declaration, rather than all times throughout the stylesheets. Author - Ananya, 17/10/22

Drawboard: Add a confirmation pop up to ensure the user knows that a drawing has been saved. This improves the user experience and also provides a confirmation of success to assist with manual testing and errors with saving files. Author - Eric, 13/10/22