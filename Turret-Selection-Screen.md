## Test Plan
Due to the state of UI, it cannot be directly JUNIT/mockito tested. Here is a test plan for the screen:
- [x] Background appears.
- [x] All turrets appear (that are added in enumumerate).
- [x] Image, description and turret name correctly display.
- [x] Clicking a turret correctly adds it to the list of turrets picked.
- [x] Clicking a turret in the list of turrets picked correctly removes turret from list.
- [x] Clicking a turret in the list when it exceeds the maximum correctly displays message.
- [x] Clicking a turret in the list when it exceeds the maximum correctly stops turrets from being added to the list.
- [x] Clicking continue takes you to the main game screen

The test was manually conducted 3 times, all tests passed (for a single resolution) but a resolution bug was found (See issue #149)