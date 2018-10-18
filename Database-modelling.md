**Users**  
CRC card:

| Responsibilities | Collaborators |
|------------------|---------------|
| create           |               |
| name             |               |
| email            |               |
| password         |               |
| picture          |               |

Database table: Users

| id | name    | email             | password | picture |
|----|---------|-------------------|----------|---------|
| 01 | Alice   | alice@email.com   | ******   | url     |
| 02 | Bob     | bob@email.com     | ******   | url     |
| 03 | Charlie | charlie@email.com | ******   | url     |
| 04 | Dave    | dave@email.com    | ******   | url     |
| 05 | Emma    | emma@email.com    | ******   | url     |

---
**Mentor**  
CRC card:


| Responsibilities | Collaborators |
|------------------|---------------|
| user id          | User          |
| bio              |               |
| skills           |               |

Database tables: Mentors  
_Contains the skills mentors are able to share with mentees_

| id | user_id | bio               | skill                       |
|----|---------|-------------------|-----------------------------|
| 01 | 01      | Marine biologist  | Cetology (dolphinology)     |
| 02 | 05      | Parachuting       | Aerodynamics and ergonomics |
| 03 | 04      | Retired astronaut | Astronomy and astrophysics  |


---
**Mentee CRC**  
CRC card:


| Responsibilities | Collaborators |
|------------------|---------------|
| user id          | User          |
| bio              |               |
| interests        |               |


Database tables: Mentees  
_Contains the interests mentees are looking to be mentored_

| id | user_id | bio                | interest                 |
|----|---------|--------------------|--------------------------|
| 01 | 02      | Ex-mathematician   | Rocket building          |
| 02 | 03      | Landscape gardener | Paper plane optimisation |
| 03 | 03      | Landscape gardener | Costal flora             |

---
**Mentorships**  
CRC card:

| Responsibilities | Collaborators |
|------------------|---------------|
| mentor user id   | Mentor        |
| mentee user id   | Mentee        |

Database table: Mentorships

| id | mentor_id | mentee_id |
|----|-----------|-----------|
| 01 | 03        | 02        |
| 02 | 02        | 01        |
| 03 | 01        | 03        |

- Having a Mentorships table allows each mentoring relationship to have an unique ID
- This table shows mentoring relationships:  
  - Alice mentors Bob  
  - Emma mentors Charlie  
  - Dave mentors Alice  
