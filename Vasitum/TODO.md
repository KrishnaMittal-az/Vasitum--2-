# TODO List for Task: Fix Student Dashboard and Add Interviewer Slot Management

## Student Dashboard Fix
- [x] Update student_dashboard.html to show "Book" button if candidateId is not null (logged in), instead of checking candidateExists

## Interviewer Slot Management
- [x] Add cancelSlot method in UiController.java (POST /ui/interviewer/{id}/slot/{slotId}/cancel)
- [x] Add deleteSlot method in UiController.java (POST /ui/interviewer/{id}/slot/{slotId}/delete)
- [x] Update interviewer_dashboard.html to add "Cancel" and "Delete" buttons for each slot in the slots list

## Verification
- [ ] Test student dashboard: Login and verify "Book" appears for open slots
- [ ] Test interviewer dashboard: Verify cancel and delete buttons work and slots update accordingly
- [ ] Ensure student and interviewer portals are in sync (cancelled/deleted slots not visible to students)
