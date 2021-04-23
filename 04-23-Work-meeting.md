People present: Diego Cabas, Jairo García, Sergio García, Francisco Díaz-Pache

We arranged a meeting to work in group. These were the things we did on this meeting:

- Worked on solving problems in file permissions (almost finished).
- Re-implemented ring system according to the new JSON friend-storing format. The friend list used to be a key-value list containing the pod and the location of each friend and the rings where different lists containing the pods. Since now the friend list is a list of JSON objects, the rings have been changed accordingly to be an attribute inside these JSONs.
- Implementation of a sketch of a notification system.
- Integration of the ring and the notification systems.
- Partially manually tested functionality in a mobile phone.
- Moved the slider from the map component to the app.
- The functionality of adding locations to the list where you had to manually write the coordinates has been changed to just being able to store your current location

Pending work:
- Solve problem with center of the map. When the intervals reload the locations, the map is automatically centered on your position. Since this happens each second, it carries serious usability problems.
- Solve problem with markers. Markers outside the selected range are painted even though they shouldn't.
- Manually testing both in mobile and desktop.
- Solve continous integration problems (again).
- Investigate cordoba after mobile testing.

Minute writer: Jairo.