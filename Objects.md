# College
`College` is the most important object using this library, `Scorecard.get_by_id()` returns this object and `Scorecard.search` returns a list of these objects.

## Properties
- `College.name -> str` - The name of the college
- `College.location -> dict` - Return the location of the college in a dictionary form (city, state, zip)
- `College.region -> int` - Return the region code of the college.
- `College.student -> StudentBody` - Return the colleges `StudentBody`
- `College.cost -> Tuition` - Return the colleges `Tuition`

# StudentBody
The object which contains information about the colleges students.

## Properties
`StudentBody.undergrad_size -> int` - Enrollment of undergraduate certificate/degree-seeking student
`Studentbody.graduate_size -> int` - Enrollment of graduate students
`StudentBody.racial_diversity -> dict` - Total percentage of each race in the undergraduate population

# Tuition
Represents the tuition and costs of attending an institution.

## Properties
- `Tuition.room_and_board -> float` - Cost of attendance: on-campus room and board
- `Tuition.overall_median -> int` - Overall median for average net price
- `Tuition.get_tuition -> int` - Base tuition and fees