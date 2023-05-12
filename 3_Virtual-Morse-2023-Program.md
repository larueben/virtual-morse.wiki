# Virtual Morse Program Overview
The program provides the following main functions:

1. A text document window for all writing activities.  
2. Interpretation of physical switch inputs (through an interposing gamepad controller) into morse code symbols or special text or email functions.
3. Conversion of morse code into English text.
4. Text-to-speech of letter, word, sentence, or entire document.
5. Email:
    * Create/send
    * Check messages
    * Read (text-to-speech)
    * Delete
    * Reply
6. Print document
7. Console window for testing/troubleshooting

## Text Document
Virtual Morse operates in a simple text doc window. It is always working with the same text document file. Note: simple management of different files could be very beneficial but Josh does not desire that complexity. There is no “save-as”. The same document is opened each time. If it was saved with content, he can pick up where he left off and continue to add.  The cursor is always positioned at the end of the document.
The current content of the document can be saved, cleared, printed, or emailed.  If the document is cleared, there is a second confirmation required (Space for yes, Backspace for no).  Also, if the doc is actually cleared, the content is saved as a separate file and put in a "dumping ground" folder for recovery if needed.

Note: Josh's workflow does not produce a very lengthy text doc within Virtual Morse.  He takes the content he has worked on for the session and "saves" it by either printing or more commonly be emailing to himself.  Later he works with a caregiver/editor to string together the work sessions' content into a larger document- his poems and novels.

## Switch Inputs
Virtual Morse monitors a COM port for status of the external switches. The Arduino conveys status of each switch by printing to serial (over USB) a corresponding number (#0-9 correlate to switches 1-10). Here are the switches and their functions:
- Switch 1 - Command: moves to command state. Pressed again moves to punctuation state. Pressed again moves back to typing state.
- Switch 2 - Shift: toggles capitalization.
- Switch 3 - Save: Saves current text document.
- Switch 4 - Space: either adds the current word or adds a space to the document.
- Switch 5 - Dot: adds a dot to the current letter.
- Switch 6 - Dash: adds a dash to the current letter.
- Switch 7 - Enter: adds current letter to the current word.
- Switch 8 - Backspace: deletes current letter and last entered character.
- Switch 9 - Command: moves to command state.  Pressed again moves to punctuation state. Pressed again moves back to typing state.
- Switch 10 - Same as Switch 9. _This switch redundant and not used in the new layout._