All API endpoints are prefixed by "/api". API endpoints are further partitioned into relevant blueprints indicated by their path's second-level.

# /api/classes

### /api/classes/create_class
insert new class object into database

**Methods**:  GET  
**Variables**:  
>"name": the class name  
>"teacher": the teacher's email address  
>"start_time": class start time  
>"end_time": class end time  

**Returns:**  

```json
{
    "class-added": true
}
```

>On Failure:

```json
{
    "class-added": false, 
    "Error": "Class Already Exists"
}
```


### /api/classes/get_class
query classes by id, name, teacher, or all.

**Methods**:  GET  
**Variables**:  
>"id": the class id  
>"name": the class name  
>"teacher": the teacher of the class  

**Returns:**  
```json
[
    {
        "class_code": "var: first class code",
        "end_time": "var: first end time",
        "id": "var: first class id (int)",
        "name": "var: first class name",
        "start_time": "var: first class start time",
        "teacher": "var: first teacher email"
    },
    {
        "class_code": "var: second class code",
        "end_time": "var: second end time",
        "id": "var: second class id (int)",
        "name": "var: second class name",
        "start_time": "var: second class start time",
        "teacher": "var: second teacher email"
    },
]
```

### /api/classes/create_ballot

### /api/classes/get_ballot

### /api/classes/create_quiz

### /api/classes/get_quiz

### /api/classes/get_student_quizzes

### /api/classes/get_quiz_questions

### /api/classes/submit_quiz

### /api/classes/get_assigned_quizzes

### /api/classes/update_quiz_assignments

# /api/congress

### /api/congress/members

### /api/congress/member_image

### /api/congress/get_bills

### /api/congress/state_members

### /api/congress/majority_senate

### /api/congress/majority

# /api/news_and_elections

### /api/news_and_elections/news_general

### /api/news_and_elections/elections

# /api/user

### /api/user/sign-up
Sign user up with given credentials
  
**Methods**:  POST  
**Variables**:

>"data":  
```json
{
    "email": "var: email",
    "password": "var: password",
    "role": "var: role"
}
```

**Returns**

>On Success:

```json
{
    "signed-up": true
}
```

>On Fail:

```json
{
    "signed-up": false, 
    "Error": "Account with that Email Already Exists"
}
```

### /api/user/login
Login user given valid credentials


**Methods**: POST  
**Variables**:

>"data":

```json
{
    "email": "var: email",
    "password": "var: password"
}
```

**Returns:**

>On Success:

```json
{
    "login": true, 
    "user": {
        "email": "var: email",
        "username": "var: username",
        "firstname": "var: first name",
        "lastname": "var: last name",
        "role": "var: role"
    },
    "access_token": "var: access token"
}
``` 

>On Fail:

```json
{
    "login": false, 
    "Error": "Invalid Credentials"
}
```

### /api/user/logout
Delete JWT cookies for the current user.

### /api/user/profile
Return information regarding the current user. Unemplemented.
