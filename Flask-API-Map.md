All API endpoints are prefixed by "/api". API endpoints are further partitioned into relevant blueprints indicated by their path's second-level. Return examples given for specific queries are shortened or abstracted.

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
>On Success:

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
        "class_code": "OK573C",
        "end_time": "19:08",
        "id": 1,
        "name": "AP civics 2",
        "start_time": "14:13",
        "teacher": "teach@teach.com"
    },
    {
        "class_code": "1VYKB3",
        "end_time": "18:08",
        "id": 2,
        "name": "AP civics 1",
        "start_time": "14:12",
        "teacher": "teach@teach.com"
    },
]
```

### /api/classes/create_ballot
insert new ballot object into database

**Methods**:  GET  
**Variables**:  
>"classid": the associated class id  
>"electionName": the name of the election  
>"selectedForms": the forms associated with the ballot  

**Returns:**  
>On Success:

```json
{
    "ballot(s)-added": true
}
```

>On Failure:

```json
{
    "ballot(s)-added": false, 
    "Error": "Ballot with that Name Already Exists"
}
```
### /api/classes/get_ballot
query ballots by id, election_title, classid, or all.

**Methods**:  GET  
**Variables**:  
>"id": the id of the ballot  
>"election_title": the title of the ballot  
>"classid": the associated class id  

**Returns:**  
```json
[
    {
        "classid": 1,
        "election_title": "Election 1",
        "id": 1
    },
    {
        "classid": 1,
        "election_title": "Election 2",
        "id": 2
    }
]
```

### /api/classes/create_quiz
insert new quiz object into database

**Methods**:  GET  
**Variables**:  
>"title": the title of the quiz  
>"questions": the quiz's questions  
>"email": the email of the associated teacher  
>"due_date": the due date for the quiz   

**Returns**:  
>On Success:

```json
{
    "quiz_created": true
}
```

>On Failure:

```json
{
    "quiz_created": false, 
    "Error": "insufficient variables"
}
```

### /api/classes/get_quiz
IDK what is going on with this

### /api/classes/get_student_quizzes
Get quizzes available for student.

**Methods**: GET  
**Variables**:  
>"email": the email of the student  

**Returns**:  
>On Success:

```json
[
    {
        "due_date": null,
        "grade": null,
        "quizId": 1,
        "title": "Quiz 1"
    },
    {
        "due_date": null,
        "grade": null,
        "quizId": 2,
        "title": "Quiz 2"
    }
]
```

>On Failure:

```json
{
    "error": "No quizzes exist for class given"
}
```
### /api/classes/get_quiz_questions
Returns the questions associated with a quiz.

**Methods**: GET  
**Variables**:  
>"quizId": the id of the quiz 

**Returns**:  
>On Success:

```json
[
    {
        "choices": [
            {
                "letter": "A",
                "text": "Diane Rodham Clinton"
            },
            {
                "letter": "B",
                "text": "Trumpy"
            },
            {
                "letter": "C",
                "text": "Both."
            }
        ],
        "question_id": 7,
        "question_type": "MC",
        "text": "Who is the president?"
    },
    {
        "question_id": 8,
        "question_type": "TF",
        "text": "Pence is vice president."
    }
]
```

### /api/classes/submit_quiz
submit a quiz on behalf of student

**Methods**: GET  
**Variables**:  
>"email": the student's email
>"answers": the student's answers
>"quizId": the student's answers to the quiz

**Returns**:  
```json
{
    "success": "quiz has been submitted"
}
```

### /api/classes/get_assigned_quizzes
get a list of all quizzes created by a teacher

**Methods**: GET  
**Variables**:  
>"email": the email of the teacher

**Returns**:
```json
[
    {
        "listOfClasses": [
            {
                "classId": 1,
                "classTitle": "AP Civics 1",
                "selected": false
            },
            {
                "classId": 2,
                "classTitle": "AP Civics 2",
                "selected": true
            }
        ],
        "quizId": 2,
        "title": "Quiz 1"
    },
    {
        "listOfClasses": [
            {
                "classId": 1,
                "classTitle": "AP Civics 1",
                "selected": false
            },
            {
                "classId": 2,
                "classTitle": "AP Civics 3",
                "selected": true
            }
        ],
        "quizId": 3,
        "title": "Quiz 2"
    }
]
```

### /api/classes/update_quiz_assignments
update quiz assignments

**Methods**: GET  
**Variables**:  
>"data": jsonified list of classes

**Returns**:  
```json
{
    "success": "Changes successfully saved."
}
```
# /api/congress

### /api/congress/members
Return a list of federal congressional members

**Methods**: GET  
**Variables**:  
>"branch": the branch (house or senate) for which to fetch  
>"update": if True, update the database

**Returns**:  
>On Update: The number of new congressional members added to the database.  
>On Fetch:

```json
[
    {
        "branch": "house",
        "contact_form": null,
        "dob": "1946-05-27",
        "facebook": "CongresswomanAdams",
        "first_name": "Alma",
        "id": "A000370",
        "last_name": "Adams",
        "middle_name": null,
        "party": "D",
        "phone": "202-225-1510",
        "state": "NC",
        "twitter": "RepAdams",
        "website": "https://adams.house.gov",
        "youtube": null
    },
    {
        "branch": "house",
        "contact_form": null,
        "dob": "1965-07-22",
        "facebook": "RobertAderholt",
        "first_name": "Robert",
        "id": "A000055",
        "last_name": "Aderholt",
        "middle_name": "B.",
        "party": "R",
        "phone": "202-225-4876",
        "state": "AL",
        "twitter": "Robert_Aderholt",
        "website": "https://aderholt.house.gov",
        "youtube": "RobertAderholt"
    }
]
```

### /api/congress/member_image
Return a federal congressional members' portrait

**Methods**: GET  
**Variables**:  
>"id": the id of the senator for which to fetch a portrait

**Returns**:  
```json
{
    "id": "A000370",
    "image_url": "https://www.congress.gov/img/member/a000370_200.jpg"
}
```

### /api/congress/get_bills
Return a list of bills on the floor

**Methods**: GET  
**Variables**:  
>"update": if True, update the database

**Returns**:  
>On Update: The number of new bills added to the database.  
>On Fetch:  
```json
[
    {
        "content_url": "https://www.congress.gov/118/bills/sres416/BILLS-118sres416ats.htm",
        "number": 416,
        "summary_long": "Danielger, a former employee of the Office of the Secretary of the Senate, is authorized to provide testimony in the case of United States v. Sullivan, except concerning which a privilege should be asserted. The Senate Legal Counsel is authorized to represent him and any current or former officer or employee of the Secretary's office in connection with the production of evidence authorized in this resolution. (Sec. 2) Prohibits: (1) the privileges of the Senate and of the Standing Rules of the Senate with respect to any subpoena, order, or request for evidence relating to their responsibilities; (2) the privileges of the Senate and of the Standing Rules of the Senate with respect to any subpoena, order, or request for evidence relating to their responsibilities; or (3) any evidence under the control or possession of the Senate, by the judicial or administrative process, from being taken from such control or possession but by permission of the Senate...",
        "summary_med": "Danielger, a former employee of the Office of the Secretary of the Senate, is authorized to provide testimony in the case of United States v. Sullivan, except concerning which a privilege should be asserted. The Senate Legal Counsel is authorized to represent Mr. Danielger, and any current or former officer or employee of the Secretary's office, in connection with the production of evidence authorized in this resolution...",
        "summary_short": "Danielger, a former employee of the Office of the Secretary of the Senate, is authorized to provide testimony in the case of United States v. Sullivan, except concerning which a privilege should be asserted. The Senate Legal Counsel is authorized to represent",
        "title": "A resolution to authorize testimony and representation in United States v. Sullivan."
    },
    {
        "content_url": "https://www.congress.gov/118/bills/sres414/BILLS-118sres414ats.htm",
        "number": 414,
        "summary_long": ". (Sec. 1) This bill has not been amended since it was reported to the Senate on July 19, 2018. (Sec. 2) The bill has not been amended since it was reported to the Senate on July 19, 2018. (Sec. 3) The summary of that version is repeated here. (Sec. 4) This bill has not been amended since it was reported to the Senate on September 25, 2018. (Sec. 5) The bill has not been amended since it was reported to the Senate on September 25, 2018. (Sec. 6) This bill has not been amended since it was reported to the Senate on September 25, 2018. (Sec. 7) This bill has not been amended since it was reported to the Senate on September 25, 2018. (Sec. 8) The bill has not been amended since it was reported to the Senate on September 25, 2018. (Sec. 9) This bill has not been amended since it was reported to the Senate on September 25, 2018...",
        "summary_med": ". (Sec. 1) This bill has not been amended since it was reported to the Senate on July 19, 2018. (Sec. 2) The bill has not been amended since it was reported to the Senate on July 19, 2018. (Sec. 3) The summary of that version is repeated here. (Sec. 4) This bill has not been amended since it was reported to the Senate on June 2, 2018...",
        "summary_short": ". (Sec. 1) This bill has not been amended since it was reported to the Senate on July 19, 2018. (Sec. 2) The bill has not been amended since it was reported to the Senate on July 19, 2018. (Sec. 3)",
        "title": "A resolution designating October 8, 2023, as \"National Hydrogen and Fuel Cell Day\"."
    },
]
```

### /api/congress/state_members
Return a list of state congress members

**Methods**: GET  
**Variables**:  
>"state": the state for which to fetch congress members  
>"branch": the branch (house or senate) for which to fetch  
>"update": if True, update the database

**Returns**:  
>On Update: The number of new state congressional members added to the database.  
>On Fetch:  
```json
[
    {
        "branch": "Senate",
        "district": 10,
        "id": "ocd-person/84d43460-8578-4b85-b2ee-7f6849e270d8",
        "image_url": "https://www.legislature.state.al.us/pdf/senate/members/Jones_10.png",
        "name": "Andrew Jones",
        "openstates_url": "https://openstates.org/person/andrew-jones-42dxpCu7ZGZ8nizXhcy3rM/",
        "party": "Republican",
        "state": "AL"
    },
    {
        "branch": "Senate",
        "district": 14,
        "id": "ocd-person/15ebe01e-1447-4bdb-8dfb-e9d5948b872d",
        "image_url": "https://www.legislature.state.al.us/pdf/senate/members/Weaver_14.png",
        "name": "April Weaver",
        "openstates_url": "https://openstates.org/person/april-weaver-fMdK4Bm5Dr84tOXsTCOr7/",
        "party": "Republican",
        "state": "AL"
    }
]
```

### /api/congress/majority_senate

### /api/congress/majority

# /api/news_and_elections

### /api/news_and_elections/news_general

Returns a list of news articles with titles, abstracts, dates, and images for each article

**Methods**: GET  
**Variables**:  
>"update": if True, update database

**Returns**:  
```json
{
    "title": "Hamas and Israeli troops clash in Gaza ahead of war’s ‘next stage’",
    "abstract": "https://www.congress.gov/img/member/a000370_200.jpg",
    "published_date": "10-22-2023, 4:21 PM",
    "url": "https://www.cnn.com/2023/10/22/middleeast/israel-gaza-hamas-war-sunday-intl-hnk/index.html",
    "company": "CNN",
    "imgUrl": "https://media.cnn.com/api/v1/images/stellar/prod/231022111710-01-israel-troops-gaza-border-1022.jpg?q=w_1110,c_fill/f_webp"
}
```

### /api/news_and_elections/elections

Returns a list of upcoming elections, names, and dates from the Google Voter Information Project API

**Methods**: GET  
**Variables**:  
>"update": if True, update database

**Returns**:  
```json
{
    "id": "1001",
    "name": "Louisiana Gubernatorial Election",
    "electionDay": "2023-10-14"
}
```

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
Return information regarding the current user. Unimplemented.
