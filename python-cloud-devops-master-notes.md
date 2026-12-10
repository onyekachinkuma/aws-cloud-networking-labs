# Python Cloud/DevOps Master Learning Notes

**Learner:** Onyekachi Nkuma  
**Environment:** Ubuntu 26.04.1 LTS (WSL)  
**Python Version:** Python 3.14.4  
**Learning Path:** Cloud/DevOps Engineering  
**Current Stage:** Python Fundamentals

---

# PART 1: PYTHON FUNDAMENTALS

## 1. What Is Python?

Python is a programming language used for:
- Automation and scripting.
- Cloud engineering.
- Data processing.
- Application development.
- Working with APIs.
- Managing cloud infrastructure.

In Cloud/DevOps, Python helps automate repetitive tasks and interact with AWS through Boto3.

## 2. Variables and Data Types

A variable stores information.

```python
name = "Onyekachi"
age = 25
height = 1.75
is_learning = True
```

Common data types:

| Type | Example |
|---|---|
| String | "AWS" |
| Integer | 25 |
| Float | 1.75 |
| Boolean | True / False |
| List | ["AWS", "Linux"] |
| Dictionary | {"region": "us-east-1"} |
| Set | {"us-east-1", "eu-west-1"} |

Use `type()` to check a variable's data type.

```python
print(type(name))
print(type(age))
```

## 3. Arithmetic Operators

```python
print(10 + 3)   # Addition: 13
print(10 - 3)   # Subtraction: 7
print(10 * 3)   # Multiplication: 30
print(10 / 3)   # Division
print(10 // 3)  # Floor division: 3
print(10 % 3)   # Modulus: 1
print(10 ** 3)  # Exponentiation: 1000
```

## 4. Comparison Operators

Comparison operators return True or False.

```python
print(10 > 5)
print(10 < 5)
print(10 == 10)
print(10 != 5)
print(10 >= 10)
print(5 <= 10)
```

## 5. Boolean Values

Boolean values are `True` and `False`.

They are useful for checking conditions, permissions and server states.

## 6. Conditional Statements

### if

```python
age = 20

if age >= 18:
    print("Access granted")
```

### if and else

```python
server_status = "running"

if server_status == "running":
    print("Server is operational")
else:
    print("Server is not running")
```

### elif

```python
score = 65

if score >= 80:
    print("Excellent")
elif score >= 60:
    print("Good")
else:
    print("Keep practising")
```

## 7. Indentation

Python uses indentation to identify code blocks.

```python
if True:
    print("Inside the condition")

print("Outside the condition")
```

The indented line belongs to the if block.

## 8. Logical Operators

- `and`: All conditions must be True.
- `or`: At least one condition must be True.
- `not`: Reverses a Boolean value.

```python
age = 25
has_permission = True
is_blocked = False

if age >= 18 and has_permission and not is_blocked:
    print("Access granted")
else:
    print("Access denied")
```

## 9. Running Python in Ubuntu

Start the Python interpreter:

```bash
python3
```

Exit it using:

```python
exit()
```

Run a Python script:

```bash
python3 hello.py
```

Run Python directly through a Bash heredoc:

```bash
python3 - <<'PY'
print("Hello, Python")
PY
```

---

# PART 2: PYTHON LISTS

## 10. What Is a List?

A list stores multiple items in one variable.

Lists:
- Maintain their order.
- Allow duplicate values.
- Can be changed after creation.
- Support indexing.

```python
services = ["EC2", "S3", "RDS"]

print(services)
```

## 11. Accessing List Items

Python indexing starts at zero.

```python
services = ["EC2", "S3", "RDS"]

print(services[0])  # EC2
print(services[1])  # S3
print(services[2])  # RDS
```

Negative indexing starts from the end.

```python
print(services[-1])  # RDS
```

## 12. Changing List Items

```python
services[1] = "Lambda"

print(services)
```

Expected output:

```text
['EC2', 'Lambda', 'RDS']
```

## 13. Adding List Items

Use `append()` to add an item at the end.

```python
services.append("S3")
```

Use `insert()` to add an item at a specific position.

```python
services.insert(1, "CloudWatch")
```

Use `extend()` to add multiple items.

```python
services.extend(["IAM", "VPC"])
```

## 14. Removing List Items

```python
services.remove("EC2")
```

`remove()` deletes a matching value.

```python
services.pop()
```

`pop()` removes and returns an item. Without an index, it removes the last item.

```python
del services[0]
```

`del` deletes an item using its index.

```python
services.clear()
```

`clear()` removes all items but leaves the list itself.

## 15. Other Useful List Operations

```python
regions = ["us-east-1", "eu-west-1", "af-south-1"]

print(len(regions))
print(regions.index("eu-west-1"))
print("us-east-1" in regions)
print(regions[-1])
```

- `len()`: Counts items.
- `index()`: Finds the position of an item.
- `in`: Checks whether an item exists.
- `not in`: Checks whether an item does not exist.
- `clear()`: Empties the list.

## 16. Practical List Exercise

```python
regions = ["us-east-1", "eu-west-1", "af-south-1"]

regions.append("ca-central-1")
regions.remove("eu-west-1")

print(regions)
```

Expected output:

```text
['us-east-1', 'af-south-1', 'ca-central-1']
```

---

# PART 3: PYTHON DICTIONARIES

## 17. What Is a Dictionary?

A dictionary stores information in key-value pairs.

It is useful for storing structured information about servers, users and cloud resources.

```python
server = {
    "name": "web-server-01",
    "region": "us-east-1",
    "environment": "production",
    "status": "running"
}
```

A dictionary uses keys to identify values.

## 18. Accessing Dictionary Values

```python
print(server["name"])
print(server["region"])
```

Expected output:

```text
web-server-01
us-east-1
```

You can also use `get()`:

```python
print(server.get("status"))
```

`get()` can return None when a key is missing, instead of raising a KeyError.

## 19. Adding and Updating Values

```python
server["instance_type"] = "t2.micro"
```

Update an existing value:

```python
server["environment"] = "development"
```

Use `update()` to change multiple values:

```python
server.update({
    "environment": "production",
    "status": "stopped"
})
```

## 20. Removing Dictionary Items

```python
server.pop("status")
```

`pop()` removes a key and returns its value.

```python
del server["region"]
```

`del` removes a specified key.

```python
server.clear()
```

`clear()` removes all key-value pairs.

## 21. Checking Dictionary Contents

```python
print("name" in server)
print("status" not in server)
print(len(server))
```

Important:
- `in` checks dictionary keys.
- `not in` checks whether a key is absent.
- `len()` counts key-value pairs.

## 22. Copying Dictionaries

```python
server_copy = server.copy()
```

This creates a shallow copy.

A shallow copy creates a new outer dictionary, but nested objects may still be shared.

Example:

```python
original = {"name": "web-server", "status": "running"}
copied = original.copy()

copied["status"] = "stopped"

print(original)
print(copied)
```

Changing a top-level value in the copied dictionary does not change the original.

## 23. Dictionary Keys, Values and Items

```python
print(server.keys())
print(server.values())
print(server.items())
```

- `keys()`: Returns dictionary keys.
- `values()`: Returns dictionary values.
- `items()`: Returns key-value pairs.

Convert dictionary views into lists:

```python
print(list(server.keys()))
print(list(server.values()))
print(list(server.items()))
```

## 24. Dictionary Constructors

A dictionary can also be created using `dict()`.

```python
server = dict(
    name="web-server-01",
    region="us-east-1",
    status="running"
)
```

## 25. Dictionary Equality

Two dictionaries can be compared using `==`.

```python
server1 = {"name": "web", "status": "running"}
server2 = {"name": "web", "status": "running"}

print(server1 == server2)
```

Expected output:

```text
True
```

Dictionary equality compares their key-value contents, not their insertion order.

## 26. Nested Dictionaries

A nested dictionary contains another dictionary.

```python
cloud_server = {
    "name": "web-server-01",
    "region": "us-east-1",
    "network": {
        "vpc_id": "vpc-123456",
        "subnet_id": "subnet-345678",
        "availability_zone": "us-east-1a"
    }
}
```

Access a nested value:

```python
print(cloud_server["network"]["vpc_id"])
```

Expected output:

```text
vpc-123456
```

Access the availability zone:

```python
print(cloud_server["network"]["availability_zone"])
```

Expected output:

```text
us-east-1a
```

## 27. Looping Through Nested Dictionaries

```python
for key, value in cloud_server["network"].items():
    print(key, value)
```

Expected output:

```text
vpc_id vpc-123456
subnet_id subnet-345678
availability_zone us-east-1a
```

This technique is useful when processing structured cloud configuration.

---

# PART 4: PYTHON FUNCTIONS

## 28. What Is a Function?

A function is a reusable block of code designed to perform a specific task.

Use `def` to define a function.

```python
def greet():
    print("Hello, welcome to Python!")

greet()
```

## 29. Parameters and Arguments

Parameters are variables in a function definition.

Arguments are actual values passed when calling a function.

```python
def get_server_info(server_name, region):
    print(server_name)
    print(region)

get_server_info("Production", "us-east-1")
```

## 30. Print Versus Return

`print()` displays information.

`return` sends a result back to the caller.

```python
def add_numbers(a, b):
    return a + b

result = add_numbers(10, 5)
print(result)
```

Expected output:

```text
15
```

## 31. Default Parameters

A default parameter has a predefined value.

```python
def calculate_cost(hourly_cost, server_count=1):
    return hourly_cost * 24 * 30 * server_count

print(calculate_cost(0.05))
print(calculate_cost(0.05, 3))
```

## 32. Positional and Keyword Arguments

Positional arguments are matched by their position.

```python
get_server_info("Production", "us-east-1")
```

Keyword arguments identify parameters by name.

```python
get_server_info(region="us-east-1", server_name="Production")
```

## 33. Variable Scope

Local variables are created inside functions.

Global variables are created outside functions.

```python
region = "us-east-1"

def show_region():
    print(region)

show_region()
```

A local variable normally cannot be accessed outside its function.

## 34. Returning Multiple Values

```python
def get_server_info():
    return "Production", "us-east-1", "AWS"

server, location, platform = get_server_info()

print(server)
print(location)
print(platform)
```

Python returns multiple values together as a tuple.

## 35. Importing Functions

Functions can be reused from another Python file.

```python
from functions import calculate_monthly_cost

total = calculate_monthly_cost(0.10, 2)

print(total)
```

This avoids copying the same function into different scripts.

## 36. The Main Guard

```python
if __name__ == "__main__":
    print("This file is running directly")
```

The main guard helps separate code that should execute directly from code that should be reusable when imported.

## 37. Floating-Point Formatting

Use `:.2f` to display two decimal places.

```python
cost = 0.10 * 24 * 30 * 2

print(f"Monthly cost: ${cost:.2f}")
```

This is useful when displaying estimated cloud costs.

---

# PART 5: JSON FILE HANDLING

## 38. What Is JSON?

JSON means JavaScript Object Notation.

It is a common format for storing and exchanging structured information.

Cloud services and REST APIs frequently use JSON.

Example:

```json
{
    "server_name": "web-server-01",
    "region": "us-east-1",
    "status": "running"
}
```

## 39. Python Dictionaries and JSON

Python dictionaries and JSON objects have similar structures.

However, JSON is a text format, while a Python dictionary is a Python data structure.

Use the `json` module to work with JSON.

## 40. Writing JSON to a File

```python
import json

server = {
    "name": "web-server-01",
    "region": "us-east-1",
    "status": "running"
}

with open("server.json", "w") as file:
    json.dump(server, file, indent=4)
```

`json.dump()` writes Python data into a JSON file.

`indent=4` makes the file easier to read.

## 41. Reading JSON from a File

```python
import json

with open("server.json", "r") as file:
    server = json.load(file)

print(server)
print(server["region"])
```

`json.load()` reads JSON from a file and converts it into Python data.

## 42. Updating JSON Data

```python
import json

with open("server.json", "r") as file:
    server = json.load(file)

server["status"] = "stopped"

with open("server.json", "w") as file:
    json.dump(server, file, indent=4)
```

This reads, updates and saves the JSON data.

## 43. JSON Conversion Methods

| Method | Purpose |
|---|---|
| `json.dump()` | Write JSON to a file |
| `json.load()` | Read JSON from a file |
| `json.dumps()` | Convert Python data to a JSON string |
| `json.loads()` | Convert a JSON string into Python data |

---

# PART 6: ERROR HANDLING

## 44. Why Error Handling Matters

Error handling allows a program to respond to problems without crashing unexpectedly.

For example:
- A file may not exist.
- A JSON file may contain invalid data.
- A value may have the wrong type.
- A calculation may receive invalid input.

## 45. try and except

```python
try:
    number = int(input("Enter a number: "))
    print(number)
except ValueError:
    print("Please enter a valid number")
```

`try` contains code that might produce an error.

`except` handles the specified error.

## 46. FileNotFoundError

```python
try:
    with open("missing.json", "r") as file:
        print(file.read())
except FileNotFoundError:
    print("File not found")
```

This handles the situation where the requested file does not exist.

## 47. JSONDecodeError

```python
import json

try:
    with open("invalid_server.json", "r") as file:
        server = json.load(file)
except json.JSONDecodeError:
    print("The JSON file contains invalid data")
```

This handles incorrectly formatted JSON.

## 48. finally

The `finally` block executes whether an exception occurs or not.

```python
try:
    print("Checking server configuration")
except Exception as error:
    print(error)
finally:
    print("Configuration check completed")
```

`finally` is useful for cleanup and completion actions.

---

# PART 7: CLOUD SERVER COST CALCULATOR

## 49. Creating a Reusable Cost Function

Our practical Cloud/DevOps exercise used:

```python
def calculate_monthly_cost(hourly_cost, server_count=1, days=30):

    if hourly_cost < 0:
        raise ValueError("Hourly cost cannot be negative")

    if server_count <= 0:
        raise ValueError("Server count must be positive")

    if days <= 0:
        raise ValueError("Days must be positive")

    monthly_cost = hourly_cost * 24 * days * server_count

    return monthly_cost
```

Important concepts:

- `raise ValueError` deliberately reports invalid input.
- Default parameters simplify function calls.
- `return` makes the calculated result reusable.

## 50. Our Practical Cost Report

```python
from functions import calculate_monthly_cost

production = calculate_monthly_cost(0.05, 3)
development = calculate_monthly_cost(0.05, 2)
testing = calculate_monthly_cost(0.05)
weekly = calculate_monthly_cost(0.05, 3, 7)

print(f"Production: ${production:.2f}")
print(f"Development: ${development:.2f}")
print(f"Testing: ${testing:.2f}")
print(f"Seven-day production: ${weekly:.2f}")
```

Expected output:

```text
Production: $108.00
Development: $72.00
Testing: $36.00
Seven-day production: $25.20
```

The calculation assumes a constant hourly rate and continuous operation.

Actual AWS billing depends on service, region, usage and pricing rules.

---

# PART 8: PYTHON SETS

## 51. What Is a Set?

A set stores unique values.

Sets:
- Do not allow duplicate elements.
- Are unordered.
- Can be modified.
- Are useful for comparing collections of values.

Example:

```python
aws_regions = {"us-east-1", "eu-west-1", "af-south-1"}

print(aws_regions)
```

The display order may differ because sets are unordered.

## 52. Creating Sets

```python
regions = {"us-east-1", "eu-west-1", "af-south-1"}
```

Using the set constructor:

```python
regions = set(["us-east-1", "eu-west-1"])
```

An empty set must be created with:

```python
empty_set = set()
```

`{}` creates an empty dictionary, not an empty set.

## 53. Duplicate Values

```python
regions = {"us-east-1", "eu-west-1", "us-east-1"}

print(regions)
```

The duplicate `us-east-1` is stored only once.

## 54. Adding Elements

```python
regions.add("ca-central-1")
```

`add()` inserts one element.

## 55. Removing Elements

```python
regions.remove("eu-west-1")
```

`remove()` raises KeyError if the element does not exist.

```python
regions.discard("eu-west-1")
```

`discard()` does not raise an error if the element is absent.

```python
regions.clear()
```

`clear()` removes all elements.

## 56. Membership and Length

```python
print("us-east-1" in regions)
print("ap-south-1" not in regions)
print(len(regions))
```

- `in`: Checks membership.
- `not in`: Checks absence.
- `len()`: Counts unique elements.

## 57. Copying Sets

```python
primary_regions = {"us-east-1", "eu-west-1"}

backup_regions = primary_regions.copy()
```

This creates a separate shallow copy of the set.

## 58. Set Union

Union combines all unique elements from two sets.

```python
primary_regions = {"us-east-1", "eu-west-1", "af-south-1"}

backup_regions = {"eu-central-1", "af-south-1", "eu-west-1"}

print(primary_regions.union(backup_regions))
```

The `|` operator can also perform union:

```python
print(primary_regions | backup_regions)
```

## 59. Set Intersection

Intersection returns elements shared by both sets.

```python
print(primary_regions.intersection(backup_regions))
```

The `&` operator also works:

```python
print(primary_regions & backup_regions)
```

## 60. Set Difference

Difference returns elements in the first set that are not in the second.

```python
print(primary_regions.difference(backup_regions))
```

The `-` operator also works:

```python
print(primary_regions - backup_regions)
```

Difference is directional: reversing the sets can produce a different result.

## 61. Symmetric Difference

Symmetric difference returns elements found in either set, but not both.

```python
print(primary_regions.symmetric_difference(backup_regions))
```

The `^` operator also works:

```python
print(primary_regions ^ backup_regions)
```

## 62. Subsets and Supersets

A subset contains elements that are all present in another set.

```python
production_regions = {"us-east-1", "eu-west-1"}

all_regions = {
    "us-east-1",
    "eu-west-1",
    "af-south-1"
}

print(production_regions.issubset(all_regions))
```

A superset contains all elements of another set.

```python
print(all_regions.issuperset(production_regions))
```

Both examples return:

```text
True
```

## 63. Practical AWS Region Set Exercise

```python
primary_regions = {
    "us-east-1",
    "eu-west-1",
    "af-south-1",
    "us-west-2",
    "ap-south-1"
}

backup_regions = {
    "eu-central-1",
    "af-south-1",
    "eu-west-1"
}

print("Primary AWS Regions:", primary_regions)
print("Backup AWS Regions:", backup_regions)

print("All Available Regions:",
      primary_regions.union(backup_regions))

print("Shared Regions:",
      primary_regions.intersection(backup_regions))

print("Primary Only:",
      primary_regions.difference(backup_regions))

print("Different Regions:",
      primary_regions.symmetric_difference(backup_regions))
```

This practical demonstrates how sets can compare two collections of AWS regions.

---

# PART 9: PRACTICAL QUESTIONS AND CHECKPOINTS

Use these questions to test your understanding.

## Fundamentals

1. What is a variable?
2. What is the difference between an integer and a float?
3. What does `==` mean?
4. What is the purpose of `elif`?
5. What is the difference between `and` and `or`?

## Lists

6. What is the first index of a Python list?
7. What does negative indexing do?
8. What is the difference between `append()` and `extend()`?
9. What is the difference between `remove()` and `pop()`?
10. What does `clear()` do?

## Dictionaries

11. What is a key-value pair?
12. How do you retrieve a dictionary value?
13. What is the difference between `get()` and direct key access?
14. What does `items()` return?
15. What is a nested dictionary?
16. How do you retrieve the availability zone from `cloud_server`?

## Functions

17. What is the purpose of `def`?
18. What is the difference between parameters and arguments?
19. What is the difference between `print()` and `return`?
20. What is a default parameter?
21. What is variable scope?
22. Why do we use the main guard?

## JSON and Error Handling

23. What does JSON stand for?
24. What is the difference between `json.dump()` and `json.load()`?
25. What does `try` do?
26. What is the purpose of `except`?
27. What does `finally` do?
28. What is a JSONDecodeError?

## Sets

29. Can a set contain duplicate values?
30. Are sets ordered?
31. What is the difference between `remove()` and `discard()`?
32. What does `union()` do?
33. What does `intersection()` do?
34. What does `difference()` do?
35. What does `symmetric_difference()` do?
36. What is the difference between a subset and a superset?

---

# PART 10: CLOUD/DEVOPS ROADMAP

Our planned learning order:

| Stage | Topic | Status |
|---|---|---|
| 1 | Linux fundamentals | Completed |
| 2 | Git and GitHub | Completed |
| 3 | Bash fundamentals | In progress |
| 4 | AWS fundamentals and AWS CLI | Fundamentals completed |
| 5 | Python fundamentals | Current stage |
| 6 | REST APIs, JSON and requests | Upcoming |
| 7 | Terraform | Upcoming |
| 8 | Docker and ECR | Upcoming |
| 9 | GitHub Actions and webhooks | Upcoming |
| 10 | Kubernetes and APIs | Upcoming |
| 11 | CloudWatch | Upcoming |

## Upcoming Python Topics

1. Python lists, dictionaries and sets revision exercises.
2. Python loops and practical automation.
3. Python modules and packages.
4. Python automation with AWS Boto3.
5. AWS resource discovery using read-only API calls.
6. REST APIs and HTTP requests.
7. JSON processing and API response handling.

## Learning Method

For each practical lesson:

- Explain the concept in beginner-friendly language.
- Give one command or exercise at a time.
- Explain what the command does.
- Explain where to run it.
- Show expected output.
- Explain the result.
- Ask practical questions naturally during lessons.
- Avoid repeating completed exercises unnecessarily.

## AWS Safety Rules

Our AWS learning exercises must clearly distinguish between read-only operations and resource-changing operations.

Use read-only AWS commands unless we explicitly agree to a different lab.

Examples of read-only commands include:

```bash
aws ec2 describe-instances --profile CloudLab --region us-east-1
```

```bash
aws ec2 describe-vpcs --profile CloudLab --region us-east-1
```

These commands retrieve information; they do not create, modify or delete AWS resources.

---

# FINAL CHECKPOINT

**Current learning stage:** Python fundamentals and data structures.

**Last completed topic:** Python sets and AWS region set operations.

**Last practical:** Combining primary and backup AWS region sets using union, intersection, difference and symmetric difference.

**Next action:** Complete the consolidated learning note, review it, commit it to GitHub, and continue the Python learning roadmap.

**Long-term goal:** Become a Cloud Support / Cloud Engineer with practical Linux, AWS, Python, Terraform, Docker and CI/CD skills.

---


---

# PART 11: PYTHON FILE HANDLING AND LOG MONITORING

## 64. Reading Files with `with open()`

Python can read information stored in files. In Cloud/DevOps, log files are important because they contain information about what is happening on a server or application.

Example:

```python
with open("server.log", "r") as file:
    for line in file:
        print(line.strip())


```

## 65. Filtering Log Messages

A server log may contain different message types:

- `INFO`: General information.
- `ERROR`: Something has failed.
- `WARNING`: Something may need attention.

We can use `if` and `elif` to display only the messages we need.

Example:

```python
with open("server.log", "r") as file:
    for line in file:
        if "ERROR" in line:
            print(line.strip())
        elif "WARNING" in line:
            print(line.strip())

```

## 66. Counting Errors and Warnings

We can use counters to find out how many errors and warnings are in a log file.

Example:

```python
error_count = 0
warning_count = 0

with open("server.log", "r") as file:
    for line in file:
        if "ERROR" in line:
            error_count += 1
            print(line.strip())
        elif "WARNING" in line:
            warning_count += 1
            print(line.strip())

print("Total errors:", error_count)
print("Total warnings:", warning_count)

```

## 67. Generating an Alert

A monitoring script should do more than display messages. It can also alert us when errors are found.

Example:

```python
if error_count > 0:
    print("ALERT: Errors detected! Check the server.log.")
else:
    print("No errors detected.")

```

Explanation:

- `if` checks whether the error count is greater than zero.
- `>` means greater than.
- If errors exist, Python displays an alert.
- `else` runs when no errors are found.

This is a basic example of automated monitoring logic.

## 68. Our Practical Log File

We created `server.log` containing INFO, ERROR and WARNING messages.

Our Python script was named `log_file_monitor.py`.

It read the file, displayed ERROR and WARNING messages, counted each type and generated an alert when errors were present.

## 69. Testing a Clean Log File

We also created `server_clean.log` to test the script with a different set of messages.

The test produced:

```text
Total errors: 0
Total warnings: 1
No errors detected.

```

## 70. Testing a New Server Error

We added another ERROR message to the original log file:

```bash
echo "2026-12-02 05:25:00 ERROR Failed to restart web service" >> server.log

```

The `>>` operator appends new content to the end of a file without replacing its existing content.

When we ran the script again, it detected the additional ERROR message.

Our final results were:

- Total errors: 3
- Total warnings: 2
- Alert: Errors detected! Check the server.log.

The script reads the log file each time it runs. This means the counters reflect the messages currently stored in the file.

## 71. Why Log Monitoring Matters in Cloud/DevOps

Log monitoring is useful because Cloud and DevOps engineers need to:

- Investigate application failures.
- Identify database connection problems.
- Monitor CPU and disk warnings.
- Detect service restart failures.
- Understand what happened during an incident.

This practical introduced the basic logic behind a simple log-monitoring tool.


# PART 12: AI PROMPT ENGINEERING FOR CLOUD/DEVOPS

## 72. Why AI Prompt Engineering Is Part of This Roadmap

AI Prompt Engineering is a supporting skill that helps us use AI tools effectively while learning and working in Cloud/DevOps.

We will practise using AI to:

- Explain Linux commands and Python code.
- Troubleshoot errors and understand their causes.
- Review scripts and suggest improvements.
- Generate clear technical documentation.
- Understand AWS services and infrastructure concepts.
- Plan automation workflows and API integrations.

## 73. A Good Prompt Structure

A useful prompt should provide:

1. Role: Tell the AI what role to take.
2. Context: Explain what you are working on.
3. Task: State exactly what you need.
4. Constraints: Explain what the AI should avoid or consider.
5. Expected result: Describe how you want the answer presented.

## 74. Practical Example: Using AI to Understand Log Monitoring

During our Python log-monitoring practical, we used a prompt that explained:

- Our role as a beginner learning Python for Cloud/DevOps.
- The script name: log_file_monitor.py.
- The log file: server.log.
- The task: explain with open(), for loops, if/elif conditions, counters and alerts.
- The requirement: use beginner-friendly explanations and give an exercise without immediately showing the solution.

This approach gave the AI enough context to explain the actual code we were learning.

## 75. Verify AI-Generated Answers

AI can make mistakes. We must not assume every command, explanation or code example is correct.

Before using an AI suggestion:

- Read and understand the suggested code.
- Check that file paths and filenames are correct.
- Run Python code and examine the output.
- Compare actual results with expected results.
- Check commands before executing them.
- Never run commands that create, modify or delete cloud resources without understanding them and obtaining approval.

AI should support our learning and troubleshooting. It should not replace our own understanding or verification.

# PART 13: UPDATED LEARNING CHECKPOINT

## 76. Current Python Learning Progress

Completed practical topics include:

- Python variables, data types and operators.
- Conditions and decision-making.
- JSON data and dictionaries.
- Functions and error handling.
- Lists, tuples and sets.
- File handling with with open().
- Reading files and searching for keywords.
- Log monitoring using server.log.
- Filtering ERROR and WARNING messages.
- Counting errors and warnings.
- Generating alerts when errors are detected.

Our current log-monitoring script is log_file_monitor.py.

## 77. AI Prompt Engineering Progress

AI Prompt Engineering is a mandatory supporting track.

We have practised:
- Giving AI a clear role and context.
- Writing specific instructions.
- Requesting beginner-friendly explanations.
- Using AI to understand Python code.
- Verifying AI-generated code and commands.

We will continue integrating these skills into future lessons.

## 78. Next Learning Steps

Our next Python lessons will build on the practical work already completed:

1. Strengthen Python loops and automation.
2. Learn Python modules and packages.
3. Begin Python for AWS using Boto3.
4. Continue with REST APIs, JSON and Python requests.

The main Cloud/DevOps roadmap remains in its original order:

Linux/Git/Bash → AWS fundamentals/AWS CLI → Python/Boto3 → REST APIs/JSON/requests → Terraform → Docker/ECR → GitHub Actions/webhooks → Kubernetes/API → CloudWatch.

The additional portfolio skills, including keyless GitHub Actions access, remote Linux administration and AI-assisted automation, remain supporting tracks.
# PART 14: PYTHON LOOPS, AUTOMATION AND SERVICE MONITORING

## 79. Learning Objectives

In this lesson, I used Python loops to build a service-monitoring simulation.

I learned to:

- Use a for loop to check multiple services.
- Store service names and statuses in a dictionary.
- Use a while loop to retry unavailable services.
- Use break to stop retrying when a service is available.
- Combine for and while loops.
- Count healthy and failed services.
- Display a monitoring summary.
- Distinguish services, checks, retry attempts and failures.

## 80. Understanding the for Loop

A for loop repeats instructions for every item in a collection.

Example:

    servers = ["web-server", "database", "payment-api"]

    for server in servers:
        print(f"Checking {server}")

The loop visits each server one at a time and prints its name.

## 81. Understanding the while Loop

A while loop repeats instructions as long as its condition remains True.

Example:

    attempt = 1

    while attempt <= 3:
        print(f"Checking attempt {attempt}")
        attempt += 1

The attempt variable increases by one each time. This allows the loop to stop after three attempts.
## 82. Understanding break

The break statement immediately stops the loop in which it is used.

In our monitoring script:

    if status == "available":
        print(f"{service} is healthy")
        healthy_count += 1
        break

When a service is available, break stops the while loop. Python then moves to the next service in the outer for loop.

## 83. Combining for and while Loops

Our monitoring script uses two loops:

- The for loop visits each service in the dictionary.
- The while loop retries a service when it is unavailable.

The for loop handles multiple services, while the while loop handles retry attempts for each service.

## 84. Counting Healthy and Failed Services

We use counters to keep track of service health.

    healthy_count = 0
    failed_count = 0

When a service is available:

    healthy_count += 1

When a service remains unavailable after three attempts:

    failed_count += 1

We use len(services) to calculate the total number of services.

## 85. Understanding Services, Checks and Failures

These terms mean different things:

- Total services: the number of services being monitored.
- Total checks: the number of times the monitoring script checks services.
- Failed attempts: individual checks where a service is unavailable.
- Failed services: the number of services that remain unavailable after retries.

For example, if four services are monitored, two are healthy and two remain unavailable:

- Total services: 4
- Total checks: 8
- Failed attempts: 6
- Failed services: 2

An unavailable service can produce three failed attempts but still counts as only one failed service.

# PART 14: PYTHON LOOPS AND SERVICE MONITORING AUTOMATION

## 86. Multiple Service Monitoring Practical

We created `multi_service_monitor_section86.py` in our Python learning directory.

The script uses a dictionary to store multiple services and their statuses.

It combines:
- A for loop to visit each service.
- A while loop to retry unavailable services.
- An if/else condition to check service status.
- A break statement to stop retrying when a service is available.
- Counters to track healthy and failed services.

Our test contained four services:

- web-server: available
- database: unavailable
- payment-api: available
- storage: unavailable

Expected monitoring summary:

- Total services checked: 4
- Healthy services: 2
- Failed services: 2

The two unavailable services each received three attempts.

This practical demonstrates how Python can simulate monitoring multiple services.

## 87. Database Recovery Monitoring Practical

We created `service_recovery_monitor.py` in our Python learning directory.

The script uses a list to simulate changes in database availability:

    database_checks = [
        "unavailable",
        "unavailable",
        "available"
    ]

The while loop performs up to three health checks.

The script:
- Checks the database status.
- Prints a warning when the database is unavailable.
- Increases the attempt counter.
- Uses break when the database becomes available.
- Generates a final monitoring report.

Our test produced:

- Total health checks: 3
- Final database status: available
- Result: Database recovered successfully.

This is a simulation using predefined statuses. A real monitoring system would need to perform actual health checks against the database.

## 88. AI Prompt Engineering Practical

We used AI to explain our `service_recovery_monitor.py` script.

Our prompt instructed the AI to act as a senior Python Cloud/DevOps engineer and a patient beginner-level tutor.

We asked it to explain:

1. What each variable does.
2. How the Python list works.
3. How the while loop works.
4. How the if/else conditions work.
5. How break detects database recovery.
6. How the final monitoring report is generated.

We also instructed the AI not to rewrite the entire script and to use beginner-friendly explanations.

### What I learned about prompt structure

A useful technical prompt can include:

- Role: Who the AI should act as.
- Context: What I am learning.
- Task: What I want the AI to explain.
- Constraints: What the AI should avoid.
- Output requirements: How the explanation should be presented.

AI explanations are useful for learning and troubleshooting, but I should still verify the explanation against my actual Python code and test results.

## 89. Python Loops Learning Checkpoint

I have completed practical exercises covering:

- for loops.
- while loops.
- break statements.
- Combining for and while loops.
- Monitoring multiple services.
- Counting healthy and failed services.
- Understanding monitoring attempts and service failures.
- Simulating database recovery.
- Using AI prompts to understand Python automation scripts.

### Next learning stage

Continue with Python modules and packages before progressing towards:

- Python automation for AWS using Boto3.
- REST APIs.
- JSON and HTTP requests.

The main Cloud/DevOps roadmap remains unchanged. AI Prompt Engineering continues as a supporting learning track alongside the technical lessons.
