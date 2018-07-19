## Intro
We have a simple web-based API with the following functions:

* register(username, token): auth_token
  * Inputs are a username and a registration token.
  * Output is an auth token (i.e. works like a session cookie)
* history(token): messages[]
  * Input is a valid auth token
  * Output is a list of recent messages on the server
* send(token, message):
  * Inputs are a valid auth token and a message to be added to the history
  * Output is a status message

_Note: All output/response bodies from the API are json formatted_

### Setup
Building the simple chat client takes several of the themes learned and pulls them together. For this program, you will need a couple of things to get you started.  First, create a python file for your program and add the following import statements at the top of the file:

~~~python
import http.client
import os.path
import json
import urllib.parse
~~~

Next, get the Host, Port, and Registration token values from your class instructor and assign them to variables for later.

### Calling the web
Verify that you can use your web browser to access the API endpoint.  This will be in the form: `http://<host>:<port>` where `host` and `port` are the values provided by your instructor.  For this program we want to use Python instead of a web browser.  Normally you would use a higher-level web client package such as [requests](http://docs.python-requests.org/en/master/), but for this lab we are using only libraries already available in a default Python install.

To that end, you can copy the following function into your program:
~~~python
def http_get(host, port, path, params):
    conn = http.client.HTTPConnection(host, port=port)
    conn.request("GET", "{}?{}".format(path, urllib.parse.urlencode(params)))
    response = conn.getresponse()
    body = response.read()
    conn.close()
    return body.decode('ASCII')
~~~

### Obtaining a auth token
Your instructor will have provided you with a registration token but this won't work directly for any function calls except the registration. We therefore need to use it in a registration function call to obtain a valid auth token.  This can be done one of two ways:
1) Directly in your browser using the format:  `http://<host>:<port>/register?username=<username>&token=<token>`.  You will want to replace `<host>`, `<port>`, `<token>` with the values you saved in variables during setup.  The `<username>` can be the alias you want to display in the message history.

2) The second option involves building a function to call registration from within Python.  This is the more exciting option.  In the following function we also save the auth token to a file for future use. This way we don't have to keep regenerating new tokens each time we restart our program:
~~~python
def get_auth_token():
    if os.path.isfile('auth.txt'):
        f = open('auth.txt', 'r')
        token = f.read()
        f.close()
        return token
    else:
        username = input("user --> ")
        auth_response = http_get(host, port, "/register", {"username": username, "token": registration_token})
        # example response: {"auth-token": "76401b0302027aaa803900e41af6e60e", "user-number": "1"}
        json_response = json.loads(auth_response)
        if "auth-token" in json_response:
            f = open('auth.txt', 'w')
            f.write(json_response.get('auth-token'))
            f.close()
            return json_response.get('auth-token')
        elif "error" in json_response:
            print("Error: {}".format(json_response.get('error')))
            exit(0)
        else:
            print("Unknown condition: {}".format(json_response))
~~~
### Start building the Main function
The main function forms the entry point for a Python program.  It follows a specific signature as follows.  Here is some code to get you started:
~~~python
if __name__ == '__main__':
    host = "insert value" # replace with the server's hostname or ip address
    port = 8000 # replace with the server's port
    registration_token = "1234" # insert a valid registration token here
    auth_token = get_auth_token()
~~~

### Finish it off!
The rest is up to you!  The behavior you are looking to produce is something like:
* Get a valid auth token
* Take user input (hint: examine the `get_auth_token()` function)
* Use the `history` function of the chat service to get a list of messages you can print out.
* Use the `send` function of the chat service to add your own message to the history.
* It may be useful to use a `while` loop, and exit when the user types a key word such as "exit".


