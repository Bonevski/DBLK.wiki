The creation of the UML Class Diagram was done in a colaborate effort by the group. We discussed the needed classes, reworked and reshaped earlier ideas and finally came to a common ground. The UML Class Diagram was created using the guidelines learned during last semesters “Software Praktikum”.

Our idea for the room booking system is, that all new created rooms will be written into an array called “rooms” in their order of creation in “Rooms”. Additionally we create an array called “days” and an arraylist “planPerDay” in the “BookingManager”. In the “days” array we save the names(as dates) of all created “planPerDay” arraylists to distinguish days from another. The arraylist “planPerDay” will have six slots in the x-dimension to book blocks and in the y-dimension as may slots as existing rooms. Linking the Arraylist to “rooms” will make each y-dimension slot now portray available timeslots for a specific room at an specific day.

Booked time slots will be represented by userIDs written into the slots, available ones will be null.

![Model Diagram UML](https://user-images.githubusercontent.com/102671426/171505290-73b9426d-6ca5-4dec-ba3a-772bc5cf4456.jpg)



return to second subimission [Second Submission](https://github.com/Bonevski/DBLK/wiki/Second-Submission)


Known issues:
errors in Diagramm:
- arraylist<Interger>