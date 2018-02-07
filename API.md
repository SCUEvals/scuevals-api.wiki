Parameters marked in **bold** are required. Those marked in _italics_ are optional.

***

`GET /classes/<quarter_id>/<professor_id>/<course_id>`

**Roles**: Student

**Sample Response**

```
{
  "course": {
    "id": 1,
    "number": "0",
    "title": "What is Life",
    "department_id": 1
  },
  "quarter": {
    "id": 1,
    "year": 2018,
    "name": "Fall",
    "current": false
  },
  "professor": {
    "id": 1,
    "first_name": "John",
    "last_name": "Doe"
  },
  "user_posted": false
}
```

***

`GET /courses`

_quarter_id_: Limit the list to classes that were taught during a specific quarter.  
_professor_id_: Limit the list to classes that were taught by a specific professor.  

**Roles**: Student

**Sample Response**

```
[
  {
    "id": 10,
    "number": "142",
    "title": "Business Law for Accountants",
    "department_id": 1
  },
  ...
]
```

***

`GET /courses/<id>`

_embed_: Set to 'professors' to include a complete list of professors that taught this course.

**Roles**: Student

**Sample Response**

```
{
  "id": 1,
  "name": "1",
  "title": "Math Course",
  "department_id": 1,
  "evaluations": [
    {
      "id": 1,
      "quarter_id": 1,
      "version": 1,
      "data": {
        "q1": "a1",
        "q2": "a2"
      },
      "display_grad_year": true,
      "display_majors": false,
      "user_vote": "u",
      "votes_score": 0,
      "post_time": "2018-02-06T22:24:11.098122-08:00", // ISO 8601 format
      "professor": {
        "id": 1,
        "first_name": "Ben",
        "last_name": "Stiller"
      },
      "author": {
        "self": true,
        "graduation_year": 2020,
        "majors": [0]
      }
    },
    ...
  ]
  "professors": [  // only if embed is set to 'professors'
    {
      "id": 1,
      "first_name": "Mary",
      "last_name": "Doe"
    },
    ...
  ]
}
```

***

`GET /departments`

**Roles**: Student

**Sample Response**

```
[
  {
    "id": 2,
    "abbr": "ACTG",
    "school": "BUS"
  },
  ...
]
```

***

`GET /evaluations`

Returns the current user's evaluations.

**Roles**: Student

**Sample Response**

`Status Code: 200`

```
[
  {
    "id": 1,
    "version": 1,
    "data": {
      // see evaluation spec
    },
    "votes_score": 0,
    "post_time": "2018-02-06T22:24:11.098122-08:00", // ISO 8601 format
    "quarter_id": 2,
    "professor": {
      "id": 3,
      "first_name": "Thomas",
      "last_name": "Ford"
    },
    "course": {
      "id": 2,
      "number": "1",
      "title": "What is Life",
      "department_id": 2
    }
  },
  ...
]
```

***

`GET /evaluations/recent`

_count_: Number of recent evaluations to return. Defaults to 10. Has to be between 1 and 25.

Returns the most recent evaluations from all students.

**Roles**: Student

**Sample Response**

`Status Code: 200`

```
[
  {
    "id": 1,
    "version": 1,
    "data": {
      // see evaluation spec
    },
    "votes_score": 0,
    "post_time": "2018-02-06T22:24:11.098122-08:00", // ISO 8601 format
    "quarter_id": 2,
    "professor": {
      "id": 3,
      "first_name": "Thomas",
      "last_name": "Ford"
    },
    "course": {
      "id": 2,
      "number": "1",
      "title": "What is Life",
      "department_id": 2
    }
  },
  ...
]
```

***

`POST /evaluations`

**quarter_id**: The id of the quarter.  
**professor_id**: The id of the professor.  
**course_id**: The id of the course.  
**display_grad_year**: Whether the graduation year should be displayed with the evaluation.  
**display_majors**: Whether the major(s) should be displayed with the evaluation.
**evaluation**: Key/value dictionary according to the latest [[evaluation specification|Evaluations]].  

**Roles**: Student

**Sample Response**

`Status Code: 201`

```
{
  'result': 'success'
}
```

***

`DELETE /evaluations/<id>`

A student can only delete their own evaluations.

**Roles**: Student

**Sample Response**

`Status Code: 204`

***

`PUT /evaluations/<id>/vote`

**value**: The value of the vote. Should be either `u` for upvote or `d` for downvote.   

**Roles**: Student

Will return 201 if the vote did not previously exist, and 204 if the vote existed
and the value was updated.

**Sample Response**

`Status Code: 201`

***

`DELETE /evaluations/<id>/vote`

**Roles**: Student

**Sample Response**

`Status Code: 204`

***

`GET /majors`

**Roles**: Incomplete, Student

**Sample Response**

```
[
  {
    "id": 205,
    "name": "Ancient Studies"
  },
  ...
]
```

***

`GET /professors`

_course_id_: Limit the list to professors that taught the specified course.  
_quarter_id_: Limit the list to professors that taught during the specified quarter.

**Roles**: Student

**Sample Response**

```
[
  {
    "id": 1,
    "first_name": "Mary",
    "last_name": "Doe"
  },
  ...
]
```

***

`GET /professors/<id>`

_embed_: Set to 'courses' to include a complete list of courses this professor taught.

**Roles**: Student

**Sample Response**

```
{
  "id": 1,
  "first_name": "Mary",
  "last_name": "Doe",
  "evaluations": [
    {
      "id": 1,
      "quarter_id": 1,
      "version": 1,
      "data": {
        "q1": "a1",
        "q2": "a2"
      },
      "display_grad_year": true,
      "display_majors": false,
      "user_vote": "u",
      "votes_score": 0,
      "post_time": "2018-02-06T22:24:11.098122-08:00", // ISO 8601 format
      "course": {
        "id": 1,
        "number": "1",
        "title": "Math Course",
        "department_id": 1
      },
      "author": {
        "self": true,
        "graduation_year": 2020,
        "majors": [0]
      }
    },
    ...
  ],
  "courses": [ // only if embed is set to 'courses'
    {
      "id": 10,
      "number": "142",
      "title": "Business Law for Accountants",
      "department_id": 1
    },
    ...
  ]
}
```

***

`GET /search`

**q**: The search query.  
_limit_: Limit the search to X number of results in each category (professors and courses). Defaults to 50.  

**Roles**: Student

**Sample Response**

```
{
  "courses": [
    {
      "id": 188,
      "department": "CLAS",
      "number": "109",
      "title": "Hellenistic Age",
      "quarters": [
        3720
      ]
    },
    ...
  ],
  "professors": [
    {
      "id": 22,
      "first_name": "Bezanson",
      "last_name": "Michelle F."
    },
    ...
  ]
}
```

***

`PATCH /students/<id>`

**graduation_year**: The planned graduation year. Has to be within 10 years of the current year (and not before).  
**gender**: The gender, should be one of the following values: **m**, **f**, **o** (for other).  
**majors**: A list of ids of majors. Has to be between 1 and 3 majors in total.  

**Roles**: Incomplete, Student

**Sample Response**

```
{
  'result': 'success',
  'jwt': '<NEW_JWT>'
}
```

* * *

`GET /quarters`

_course_id_: Limit the list to quarters during which a specific course was taught.  
_professor_id_: Limit the list to quarters during which a specific professor taught.  

**Roles**: Student

**Sample Response**

```
[
  {
    "id": 10,
    "year": "2018",
    "name": "Winter",
    "current": true
  },
  ...
]
```
