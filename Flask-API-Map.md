All API endpoints are prefixed by "/api". API endpoints are further partitioned into relevant blueprints indicated by their path's second-level.

# /api/classes

### /api/classes/create_class

### /api/classes/get_class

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
```
{

}
```

### /api/user/login
Login user given valid credentials 
  
**Methods**: POST  
**Variables**:  
>data:  
```json
{
    "email": "the email",
    "password": "the password"
}
```

**Returns:**  
>On Success:  
```
{
    "login": True, 
    "user": {
        "email": email,
        "username": username,
        "firstname": first_name,
        "lastname": last_name,
        "role": role
    },
    "access_token": access_token
}
```  
>On Fail:  
```
{
    "login": False, 
    "Error": "Invalid Credentials"
}
```

### /api/user/logout
Delete JWT cookies for the current user.

### /api/user/profile
Return information regarding the current user. Unemplemented.
