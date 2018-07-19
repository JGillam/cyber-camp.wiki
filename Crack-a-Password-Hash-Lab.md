### The hash to be cracked is as follows:
```
203b70b5ae883932161bbd0bded9357e763e63afce98b16230be33f0b94c2cc5
```

### Download the passwords file
Your class instructor will show you where to find the passwords.txt file to use for this exercise.

### Read each password out of the file
To read a multi-line file, you can use the readlines() function of file as follows:
~~~python
f = open('my_file.txt', 'r')
lines = f.readlines()
f.close()
~~~
The above code will read the contents of my_file.txt into a Python list called `lines`.  You can than iterate over the list in a loop.  For example, to print each item in the list, simply write:
~~~python
for line in lines:
  print(line)
~~~

### Hints:
* `f.readlines()` does not remove \r or \n characters.  It may be necessary to call the `.strip()` function on each line before using it.  This will strip whitespace characters from the front and end of the string.
* Don't forget to `import hashlib`
* Hashlib requires a bytes object instead of a string.  Since we are working with a simple ascii-based password list, you can convert them into bytes objects as follows:
~~~python
password_bytes = password.encode('ascii')
~~~
Alternatively, if this does not work you can attempt to cast a string into a bytes object as follows:
~~~python
password_bytes = bytes(password, 'ascii')
~~~
* Once you have a bytes version of a password, it can be hashed and then turned into a hexdigest as follows:
~~~python
my_hash = hashlib.sha256(password_bytes).hexdigest()
~~~





