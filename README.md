# ComfyUI-RandomListPicker
Node for picking one or multiple values from a list either maintained in ComfyUI or from a file structure. Possibilities are endless but orginally thought of as a character generator.

## Modes
All random nodes have common options:

### Mode
* Manual - Only picks the values with activated checkboxes
* Random - Picks between Min(N) and Max(N) values from the total list
* Random Selected - Picks between Min(N) and Max(N) values from the total list of activated checkboxes

### Count
* Min count - Min(N) on how many picks to take from the list
* Max count - Max(N) on how many picks to take from the list

### Seperator
* Comma - ","
* Space - A whitespace
* Semicolon - ";"
* Pipe - "|"
* Newline - Adds a linebreak
* Point - Just a "."
* Point Newline - "." followed by a newline
* BREAK - "Break" with newline before and after
* empty - Adds nothing

## Prompt Selector
Selects one or many of the input fields. Outputs the selected value and/or concats multiple selection using a seperator.\
\
<img width="609" height="654" alt="image" src="https://github.com/user-attachments/assets/c803fe90-8fd2-4ec7-a834-bb0db48598bc" />\

## Random List Picker
Selects one or many values from a given list in the input field, seperator for input has to be specified. Outputs the selected value and/or concats multiple values using a seperator.\
\
<img width="988" height="575" alt="image" src="https://github.com/user-attachments/assets/bef8a940-d994-48a8-9fe6-5fea5cce2705" />\

## Prompt Combinder
Outputs a concatenated string of all non-empty fields with trailing seperator. Empty fields and their trailing seperators are ignored.\
\
<img width="805" height="807" alt="image" src="https://github.com/user-attachments/assets/84b70fd4-55e3-4a29-af79-76021448ff9e" />\

## Tag File Writer
Writes to files in the tag folder. If no name is given it writes value as newline (see Animal example), if name is given it writes as key/value pair (see Actions example)\
\
<img width="804" height="499" alt="image" src="https://github.com/user-attachments/assets/c2660868-5226-4f85-abc2-2a7bd82ab913" />\

## Automatic node generation
The custom node folder contains a "tags" folder. If you create *.txt files in the tags folder the script will read them and automatically create new  nodes for each file.\
\
<img width="506" height="128" alt="image" src="https://github.com/user-attachments/assets/07360169-ffd6-4ecf-bc2f-2f0ef32086c9" />\
\
<img width="289" height="139" alt="image" src="https://github.com/user-attachments/assets/7ff4c9fa-8d1f-4985-9339-03c1daca5611" />\
\
Example with just values\
\
<img width="163" height="83" alt="image" src="https://github.com/user-attachments/assets/ecee20b7-a00c-4708-be96-8352e5af078c" />\
\
Example with key/value pairs\
\
<img width="451" height="78" alt="image" src="https://github.com/user-attachments/assets/c2828770-12c8-44e2-ab4e-6d7820497c67" />\
\
<img width="584" height="823" alt="image" src="https://github.com/user-attachments/assets/de7c6c55-6f9f-4fe4-9c64-97849f73d883" />\
