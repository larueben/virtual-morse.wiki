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
- Switch 10 - Same as Switch 9. _This switch is redundant and not used in the new layout._

## Working with Text
### Morse Code Input
All text creation is through Morse Code inputs via the Dot and Dash switches.  Here is the text creation process (assuming the text doc window is open and cleared):
1. Dot and Dash switches are pressed to create the Morse code string of an intended letter.  For example, Josh would “type” • • — for the letter ‘u’.  At this point, nothing is in the text doc- just a string of Dots and Dashes stored in memory. The console, however, does show the current letter being built up via dots and dashes.
2. Once the Morse string for a given letter is complete, Switch 7 (SW-7) is pressed to “enter” the letter.  This triggers the program to look up the Dot/Dash string to see what letter or symbol it represents.  The matching English text letter or number or punctuation is then added, virtually, to the word being formed- but still not on the page and the program speaks the letter out loud.  If there is no match for the Morse string that was entered the program speaks “Try again” and clears the string to start over.
3. After “entering” the letter, another Dot/Dash Morse sequence is typed for the next letter, with SW-7 adding it to the current word, and so on.  Once all the letters of a word are complete, the word is added to the page using the Space switch, SW-4.  At that time the text-to-speech feature automatically reads aloud the word being added.  

So the process to enter “uaf” for example would be:
1.	• • —
2.	SW-7
3.	• —
4.	SW-7
5.	• • — •
6.	SW-7
7.	SW-4

The program holds a Morse code library for A-Z, 0-9, and punctuation: .,?/!';:-_()@.  Note that the @ symbol has a custom code of ..--
### Punctuation
The above punctuation can be added via Morse code, but the code is lengthy.  A big improvement in Virtual Morse 2023 is Punctuation Mode.  If a Command switch (1,9, or 10) is pressed twice, the system enters Punctuation Mode.  From there, switches 2-8 can be pressed a single time for:
- SW-2 - Single Quote/apostrophe '
- SW-3 - Double Quote "
- SW-4 - Exclamation Mark !
- SW 5 - Period .
- SW 6 - Comma ,
- SW 7 - Question Mark ?
- SW 8 - Hyphen -
### Capitalization
Pressing Shift (SW-2) toggles on capitalization.  After a letter is entered or if Shift is pressed a second time it automatically resets.
### Spacing
SW-4 adds the current built word to the page.  If the word is completed and a new one has not yet been started, SW-4 adds a space and the programs speaks “space.”  So usually one is typing SW-4 twice when completing a word (once to add the word and once to add a space after the word.)  
### Backspace/Delete
If no current word is being built (no letters yet added to a word) then SW-8 performs a traditional backspace and the program speaks “Back Space.”  If there is a word in progress, SW-8 deletes the last letter entered and the program speaks “Delete.”
### Enter/Return
There is no enter or return feature.  Note that one can use the normal keyboard and enter text in parallel with any activity from Morse input from the switch. Josh does not have a use for this himself but a caregiver or someone helping him edit might use that feature.
### Readback
The program can read aloud the entire document (by typing ttt) or just the last sentence by typing Command + l.
## Email
