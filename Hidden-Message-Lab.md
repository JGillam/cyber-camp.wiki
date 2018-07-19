### 1) Download the hidden message file
Your class instructor will give you the link to the file.

### 2) Read the contents of the file into a variable.
Remember that a file contents can be read using the following commands:
~~~python
f = open('filename', 'r')
text = f.read()
f.close()
~~~
Don't forget the `close()` function to close your file after reading it.  At the end of this, the text contents of your file will be in the variable `text`.

### 3) find() the hidden message
Using the find function, search across your text variable to find your message.  The message is hidden behind each lowercase 'z' character.

A reminder: find() returns the location on the string where the match was found.  For example:
~~~python
s = 'letter'
x = s.find('e')
~~~
At the end of this, x will equal 1 (i.e. the index of the first occurrence of the letter 'e'.  In order to find the next occurrence of 'e', you would need to call find with the addition of the search start location bigger than the first occurrence as follows:
~~~python
s = 'letter'
x = s.find('e', 2)
~~~
In this case find will start searching at index 2 and x will equal 4 (i.e. the next occurrence of 'e').

A result of -1 means there was no match found.



