# Syntax (Draft)
```
Print "FileScript v0.1 (Symtax Example)"

// This is a comment
/* This is a multi-line comment
It can span multiple lines
*/
```

#### Actions/Keywords - Always start with a capital letter:
   * **Add** - Add files or directories to the file list
   * **Clear** - Clear the file list
   * **Print** - Print to console
   * **For** - Loop through files or lines in a file
   * **If/Else/ElseIf** - Conditional statements
   * **Trim** - Trim a string to a certain length
   * **Replace** - Replace a substring with another substring
   * **Length**- Get the length of a string
   * **Contains** - Check if a string contains a substring
   * **Exit** - Exit the script
   * **GoTo** - Jump to any label or line, Do not use this ever, except if debugging is your hobby!

#### There are in-built variables that can be used:
   * **filename** - The current file name in a For loop
   * **line** - The current line in a For loop
   * **files** - The list of files added with Add
   * **line number** - The current line number in a For loop
   * **file count** - The total number of files in the files list
   * **line count** - The total number of lines in the current fies

#### Below are some examples

```
// Add a single folder to the inbuilt variable? files, which is an array
Add C:\Users\Asus\Desktop\Filescript to files

// Add a single file to the inbuilt variable files
Add C:\Users\Asus\Desktop\test.txt to files

// Add every text (.txt) file in a folder to files
Add C:\Users\Asus\Desktop\Filescript\*.txt to files

// Add every file and subfolder and its files to files
Add C:\Users\Asus\Desktop\Filescript\**\* to files

For file In files
    Print filename
    For line In file
        Print line Trim to 10

// This will loop over every file and every line in every file just like above but with less code
For line In files
Print line Replace "test" "TEST"
Print line length

For file In files
    If file Contains "test"
        Print "Found test in " filename
    Else
        Print "NO test in " filename

Clear files

```
