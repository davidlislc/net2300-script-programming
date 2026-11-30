Here is **Quiz 3** formatted neatly in Markdown:

---

### Quiz 1: Basic `-exec` Syntax and Termination

You want to find all files ending with `.log` in the `/var/log` directory that were modified more than 30 days ago and delete them.

Which of the following commands is **syntactically correct** to achieve this?

* A) `find /var/log -name "*.log" -mtime +30 -exec rm {}`
* B) `find /var/log -name "*.log" -mtime +30 -exec rm {} \;`
* C) `find /var/log -name "*.log" -mtime +30 -exec rm \; {}`
* D) `find /var/log -name "*.log" -mtime +30 -exec rm {} +`

> **Answer:** **B** (Note: Option **D** is also syntactically correct for batch execution, but **B** is the standard single-file termination taught in introductory modules.)
> *Explanation:* The `-exec` option requires a command terminator. It must end with either `\;` (escaped semicolon) or `+`. Without a proper terminator, `find` will throw a syntax error.


Based on the provided bash script, here are two midterm-style multiple-choice quizzes designed to test students' understanding of the `trap` command and signal handling. Both are formatted in Markdown.

---

### Quiz 1: Purpose and Signal Triggers

Examine the provided script:

```bash
#!/bin/bash

# Define a cleanup function
cleanup() {
  echo -e "\nCaught interrupt! Cleaning up temp files..."
  rm -f /tmp/my_temp_file
  exit 1
}

# Register the trap: Run 'cleanup' if SIGINT or SIGTERM is received
trap cleanup SIGINT SIGTERM

# Simulate work
touch /tmp/my_temp_file
echo "Working... Press Ctrl+C to stop me."
sleep 100

```

What will happen if a user presses `Ctrl+C` while the script is sleeping?

* A) The script will ignore the key combination and continue sleeping for 100 seconds.
* B) The shell will immediately terminate the script with a default error without executing the `rm` command.
* C) The `SIGINT` signal will be caught by the trap, executing the `cleanup` function, which deletes `/tmp/my_temp_file` and exits with status 1.
* D) The script will reboot the system because `SIGINT` has root privileges.

> **Answer:** **C**
> *Explanation:* Pressing `Ctrl+C` sends the `SIGINT` (interrupt) signal. Because the script registered `trap cleanup SIGINT SIGTERM`, catching `SIGINT` triggers the `cleanup` function, safely removing the temporary file before exiting.
> 
> 

---

### Quiz 2: Syntax and Signal Specifications

Look at the `trap` statement used in the script:

```bash
trap cleanup SIGINT SIGTERM

```

Which of the following describes the correct order of arguments for the built-in `trap` command in Bash?

* A) `trap [signals...] [command]`
* B) `trap [command] [signals...]`
* C) `trap [exit_status] [command]`
* D) `trap [signal_number] [action_function] [options]`

> **Answer:** **B**
> *Explanation:* The standard syntax for the `trap` command is `trap 'action' signal [signal ...]`, where the command/function to be executed comes first, followed by one or more signals to watch for.
> 
>

Here are two quizzes with sample code focusing on **local and global variables** in Bash functions, formatted in Markdown for your midterm.

---

### Quiz 1: Scope of Variables in Functions

Examine the following Bash script:

```bash
#!/bin/bash

var="global"

my_func() {
    local var="local"
    echo "Inside function: $var"
}

my_func
echo "Outside function: $var"

```

What will be the exact output of this script when executed?

* A)
```text
Inside function: local
Outside function: local

```


* B)
```text
Inside function: local
Outside function: global

```


* C)
```text
Inside function: global
Outside function: global

```


* D)
```text
Inside function: global
Outside function: local

```



> **Answer:** **B**
> *Explanation:* By using the `local` keyword inside `my_func`, the variable `var` is scoped strictly to that function. Changing it does not affect the global variable named `var` defined outside the function. Therefore, the outer variable remains `"global"`.

---

### Quiz 2: Implicit Globals Without the `local` Keyword

Examine the modified script below:

```bash
#!/bin/bash

count=10

modify_count() {
    count=20
    local status="active"
}

modify_count
echo "Count: $count"
echo "Status: $status"

```

What will happen when this script is executed?

* A) `Count: 20` and `Status: active`
* B) `Count: 10` and `Status: active`
* C) `Count: 20` and `Status: ` (blank or unbound variable warning for status)
* D) The script will fail with a syntax error on the `count=20` line.

> **Answer:** **C** (or depending on strict settings, `Status` will be empty)
> *Explanation:* In Bash, variables are global by default unless explicitly declared with `local`. Therefore, modifying `count` inside the function successfully changes the global `count` to `20`. However, `status` was declared with `local` inside `modify_count`, meaning it goes out of scope and ceases to exist once the function finishes executing, leaving it empty outside the function.

Here are 6 midterm-style quizzes covering `grep`, `sed`, and `awk` with sample code and explanations, formatted in Markdown.

---

### Quiz 1: Basic Text Searching with `grep`

Examine the following command and input file `data.txt`:

**`data.txt` content:**

```text
apple
pineapple
APRICOT
banana
apple pie

```

**Command:**

```bash
grep -i "^apple" data.txt

```

What will be the exact output of this command?

* A)
```text
apple
pineapple
apple pie

```


* B)
```text
apple
APRICOT
apple pie

```


* C)
```text
apple
apple pie

```


* D)
```text
apple
pineapple
APRICOT
banana
apple pie

```



> **Answer:** **C**
> *Explanation:* The `-i` flag makes the search case-insensitive, and the caret `^` is an anchor that matches lines *starting* with `apple`. While `pineapple` contains "apple", it does not start with it, and `APRICOT` starts with "APR", not "apple". Thus, only lines 1 and 5 match.

---

### Quiz 2: Basic Stream Editing with `sed`

Examine the following command:

```bash
echo "I love cats and cats are great." | sed 's/cat/dog/'

```

What will be the output of this command?

* A) `I love dogs and dogs are great.`
* B) `I love dog and cats are great.`
* C) `I love dogs and cats are great.`
* D) `I love dog and dog are great.`

> **Answer:** **B**
> *Explanation:* By default, `sed` only replaces the *first* occurrence of a pattern on each line. The first "cat" is replaced with "dog", leaving the second "cat" untouched. To replace all occurrences globally, the `g` flag (`s/cat/dog/g`) would be required.

---

### Quiz 3: Column Extraction with `awk`

Examine the file `employees.txt` and the `awk` command below:

**`employees.txt` content:**

```text
Alice Engineering 85000
Bob Marketing 62000
Charlie HR 55000

```

**Command:**

```bash
awk '$3 > 60000 {print $1, $2}' employees.txt

```

What will be the output of this command?

* A)
```text
Alice Engineering
Bob Marketing

```


* B)
```text
Alice Engineering 85000
Bob Marketing 62000

```


* C)
```text
Alice Engineering
Bob Marketing
Charlie HR

```


* D)
```text
85000
62000

```



> **Answer:** **A**
> *Explanation:* The `awk` script filters rows where the third column (`$3`, salary) is greater than `60000`. Alice (85000) and Bob (62000) match, while Charlie (55000) is filtered out. The `print $1, $2` action outputs only the first and second columns (name and department) for the matching rows.

---

### Quiz 5: Deleting Lines with `sed`

Examine the script and file below:

**`numbers.txt` content:**

```text
one
two
three
four
five

```

**Command:**

```bash
sed '2,4d' numbers.txt

```

What will be the output of this command?

* A)
```text
one
five

```


* B)
```text
two
three
four

```


* C)
```text
one
four
five

```


* D)
```text
one
two
three
five

```



> **Answer:** **A**
> *Explanation:* The `d` command in `sed` stands for "delete". Specifying `2,4` targets a range from line 2 through line 4 ("two", "three", and "four"). These lines are deleted from the stream output, leaving only line 1 ("one") and line 5 ("five").

---

### Quiz 6: `awk` Built-in Variables (`NR` and `NF`)

Examine the file `items.txt` and the `awk` command below:

**`items.txt` content:**

```text
apple banana cherry
date elderberry
fig grape honeydew kiwifruit

```

**Command:**

```bash
awk 'NF > 3 {print NR, $0}' items.txt

```

What will be the output of this command?

* A)
```text
1 apple banana cherry
2 date elderberry
3 fig grape honeydew kiwifruit

```


* B)
```text
3 fig grape honeydew kiwifruit

```


* C)
```text
1 apple banana cherry
3 fig grape honeydew kiwifruit

```


* D)
```text
fig grape honeydew kiwifruit

```



> **Answer:** **C**
> *Explanation:*
> * `NF` represents the number of fields (columns) in the current record (line).
> * Line 1 has 3 fields. Line 2 has 2 fields. Line 3 has 4 fields.
> * The condition `NF > 3` is only true for Line 3.
> * The action `print NR, $0` prints the record number (`NR = 3`) followed by the entire line (`$0`), resulting in `3 fig grape honeydew kiwifruit`.
> 
>
Here are 4 midterm-style quizzes covering `curl` testing with RESTful APIs, complete with code samples and explanations, formatted in Markdown.

---

### Quiz 1: Making a Basic GET Request

Examine the following `curl` command used to fetch user data from a RESTful API:

```bash
curl -X GET "https://api.example.com/v1/users/42"

```

Which of the following describes the function of the `-X GET` flag in this command?

* A) It specifies that data should be uploaded to the server using the GET method.
* B) It explicitly defines the HTTP request method as GET (though GET is often the default behavior for `curl`).
* C) It instructs `curl` to compress the incoming JSON payload.
* D) It enables verbose debugging output to trace the HTTP headers.

> **Answer:** **B**
> *Explanation:* The `-X` (or `--request`) flag specifies the custom request method to use when communicating with the HTTP server (e.g., `GET`, `POST`, `PUT`, `DELETE`). Note that `GET` is `curl`'s default request method, so `-X GET` is optional, but it is frequently used for clarity in scripts and documentation.

---

### Quiz 2: Sending a POST Request with JSON Data

You need to create a new resource on a RESTful API by sending a JSON payload. Examine the command below:

```bash
curl -X POST "https://api.example.com/v1/posts" \
     -H "Content-Type: application/json" \
     -d '{"title": "Hello REST", "author": "Alice"}'

```

What is the precise purpose of the `-H "Content-Type: application/json"` header in this request?

* A) It tells the server what format the *response* data will be in.
* B) It authenticates the client using an API token stored in JSON format.
* C) It informs the API server that the request body (`-d`) contains JSON-formatted data so it can parse it correctly.
* D) It forces `curl` to encrypt the payload before transmission.

> **Answer:** **C**
> *Explanation:* The `-H` flag adds an HTTP header to the request. Specifying `Content-Type: application/json` is standard practice when sending JSON data (`-d`) so the REST API knows how to parse the incoming request body.

---

### Quiz 3: Including Authentication Headers

An API endpoint requires a Bearer token for authentication. Examine the command below:

```bash
curl -H "Authorization: Bearer secret_token_123" "https://api.example.com/v1/dashboard"

```

If the server responds with an HTTP `401 Unauthorized` status code, which of the following is the most likely cause?

* A) The API endpoint URL path (`/dashboard`) is misspelled or does not exist.
* B) The token is missing, expired, or malformed, failing the server's security validation.
* C) The request method defaulted to POST instead of GET.
* D) The JSON payload format inside the URL is invalid.

> **Answer:** **B**
> *Explanation:* An HTTP `401 Unauthorized` status code explicitly indicates that the request lacks valid authentication credentials. This means the server recognized the request, but the `Authorization` header containing the Bearer token was either invalid, expired, or omitted.

---

### Quiz 4: Viewing HTTP Response Headers

When debugging a REST API, you need to see both the HTTP response status/headers and the response body. Which `curl` flag achieves this?

* A) `curl -s "[https://api.example.com/status](https://api.example.com/status)"`
* B) `curl -v "[https://api.example.com/status](https://api.example.com/status)"`
* C) `curl -i "[https://api.example.com/status](https://api.example.com/status)"`
* D) `curl -O "[https://api.example.com/status](https://api.example.com/status)"`

> **Answer:** **C**
> *Explanation:*
> * `-i` (or `--include`) includes the HTTP response headers *in the output output stream* right alongside the response body.
> * Option B (`-v`) provides verbose underlying connection and handshake details which can be overly noisy.
> * Option `-s` runs in silent mode, and `-O` saves the output to a local file.
> 
>