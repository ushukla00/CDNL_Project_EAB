# Online task integration

The controller accepts PID and study code once. UID verification remains at the controller; UID is not sent to tasks.

## Destinations

- pro_anti: https://run.pavlovia.org/ushukla/Pro_Anti/
- verbal_nback: https://run.pavlovia.org/ushukla/Verbal_NBack/
- visuospatial_nback: https://run.pavlovia.org/ushukla/Visuospatial_NBack/
- visual_search: https://run.pavlovia.org/ushukla/Visual_Search/

The researcher confirmed these project names on 2026-11-23.

## Launch and return

Task launches include participant, Session=001, Code= (empty), and return_url. Session and Code match the existing task dialog defaults. PsychoJS can hide dialog fields supplied through the URL, so participants do not re-enter codes. The loading/OK screen may remain.

Each task resolves its allocation from the canonical PID using its embedded lookup. The controller allocation CSV and O01–O24 definitions are unchanged. Successful completion redirects to the supplied return_url. The controller checks participant and expected component before advancing one step.

Questionnaire 1 remains enabled at its existing URL; questionnaire 2 remains disabled. Qualtrics must preserve participant and return_url and redirect successful completion to that return_url. Its configuration has not been verified in this change.

## Evidence and remaining checks

In-memory checks used mocked browser storage, navigation, and URL objects: 384 PIDs, 1,536 task launches, 1,920 valid component returns, and 3,840 invalid PID/component returns rejected. These are controller checks; live task completion and data saving still require verification.

A task in Pavlovia PILOTING mode needs authorized pilot access. Clean URLs in this repository contain no pilot or OAuth tokens. Verify access before testing the whole sequence.

The Visual Search size and colour-label edits are parked and were not applied.

## Manual check

Start a fresh session at the controller with an assigned PID and its valid study code. Keep the same tab open. Complete questionnaire 1, confirm the first task opens with no code typing, complete that task, and confirm return to the next controller activity. Continue through all four tasks. Verify matching PID and allocation metadata in saved data before participant release.
