The Architecture Model 
as UML
with Interfaces

The three-layer-architecture was discussed within the group and later drawn by Stefan, with consistent input by the other group members.

As seen in the diagram we decided to use three databases to create mostly independent interfaces, the “User DB”-data, the “Room DB”- and the ”Booking DB”. Each of them is connected to a consistent named manager through a interface “IUserPersistence”, “IRoomPersistence” and “IBookingDB”.  The databases are only editable by thier own managers, the “Booking Manager” will use data out of all databases to enable unique bookings and save them into the “Booking DB”. The reason behind this is that most of the day to day data writing will be done in the “Booking DB” while the “User DB” and  “Room DB” are only edited, when new users/rooms are registered or existing ones are changed.
The three managers are connected through a single interface to the “User UI”.

![Architektur Diagramm v0.2A.pptx](https://github.com/Bonevski/DBLK/files/8958007/Architektur.Diagramm.v0.2A.pptx)




Alte Version(![Architektur Diagramm](https://user-images.githubusercontent.com/102671426/171498117-8d719281-df43-41f0-aec2-75f8c06f09ef.jpg)
)

return to second submission [Second Submission](https://github.com/Bonevski/DBLK/wiki/Second-Submission)