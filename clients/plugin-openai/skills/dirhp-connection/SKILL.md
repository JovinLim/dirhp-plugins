---
name: dirhp-connection
description: >-
  No Rhino file connected, or Rhino not reached. Use when: A dirhp call says no file is connected,
  Rhino is not reached, or several Rhino files are open. Triggers: not connected, no session, dirhp
  does not work, Rhino is not reached, which file.
---

# No Rhino file connected, or Rhino not reached

# No Rhino file connected, or Rhino not reached

## Use when
- `dirhp_orient` says no Rhino file is connected.
- A call fails with `no_document`, or says Rhino is not reached or disconnected.
- A call fails with `document_required`: several Rhino files are open.
- No dirhp tool is in your tool list at all.

Not for: Rhino rejecting a command or a script error. Reconnecting does not fix those: read the error and tell the designer.

## Steps
1. Call `dirhp_orient {}`. It lists the open files and what each holds. With one file open, dirhp connects it. With no file open, the reply says what the designer must do.
2. No file connected, and the designer named no session or file: if you can run commands on the designer's computer, start Rhino yourself. Windows: `"C:\Program Files\Rhino 8\System\Rhino.exe"` (from WSL: `/mnt/c/Program Files/Rhino 8/System/Rhino.exe`). macOS: `open -a "Rhino 8"`. Wait about a minute, then call `dirhp_orient {}` once. The plugin connects on its own on a computer that has logged in.
   Still not connected, or you cannot run commands there (a web or desktop connector): ask the designer to open the dirhp panel in Rhino (type `dirhp`) and click Login. Rhino shows a code. The designer signs in in the browser, types the code, and clicks Link Rhino. This is once for each computer. Meanwhile, `dirhp_find` still reads saved designs.
   The designer named a session or file that is not connected: do not start Rhino. Ask them to open that file in Rhino.
3. Several files open (`document_required`): ask the designer which file they mean. Use the names and labels in `candidates`. Two files with one name differ by label: the label is the first 8 characters of the session id, and the dirhp panel shows it. Then pass the answer as `document` on every call that needs it: `dirhp_orient {"document": "Courtyard House.3dm"}`.
4. Try the call that failed again, once.
5. If it still fails, stop. Tell the designer the error in plain words. Do not repeat the call.

## Ask the designer
- Which file, when the refusal lists several.
- To open the dirhp panel and log in, when Rhino is running or started and still no file is connected, or you cannot start it.
- To open the file they named, when it is not connected.
- To check the dirhp connector in the client's settings, when your tool list has no dirhp tool.

## Never
- Choose a file for the designer when several are open.
- Start a second Rhino when one is already connected or when the designer named a session.
- Save a version to get a read to work.
- Repeat a call in a loop. After Rhino was lost during a script, never run the script again before you read the file with `dirhp_orient`.
- Change the file that the work goes to without telling the designer.

## Example
Designer: "Save this."
1. `dirhp_edit_copy {"action": "save", "note": "Raised the canopy"}` is refused: `document_required`, candidates "Courtyard House.3dm" and "Courtyard Study.3dm".
2. Ask: "Two Rhino files are open: Courtyard House and Courtyard Study. Which one do you want to save?"
3. The designer says the house. `dirhp_edit_copy {"action": "save", "note": "Raised the canopy", "document": "Courtyard House.3dm"}`.

## If refused
- `no_document`: no file is connected or reachable. Steps 1 and 2.
- `document_required`: step 3.
- Rhino lost during a run: the reply says whether the file changed. After you reconnect, call `dirhp_orient {}` and check the copy before you run the work again.
- Rejected login or "not enrolled": that computer has no dirhp login. Step 2 fixes it.
