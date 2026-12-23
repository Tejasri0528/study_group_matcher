# Study Group Matcher

A Python-based web application that helps students find compatible study partners based on shared courses, academic performance and availability.

## About the Project

Study Group Matcher is designed to make collaboration easier by helping students identify potential study partners with similar academic interests and schedules.

The application uses a matching algorithm to calculate compatibility scores and recommend suitable students.

## Key Features

- Student information management.
- Matching based on shared courses.
- GPA similarity comparison.
- Availability overlap calculation.
- Ranked study partner recommendations.
- REST API endpoints for retrieving students and matches.
- Demo-based agent suggestion scaffold.

## Technologies Used

- **Backend:** Python, Flask
- **Database:** SQLite
- **ORM:** SQLAlchemy
- **Frontend:** HTML, CSS, JavaScript
- **Data Validation:** Pydantic
- **Database Migrations:** Alembic
- **Agent Integration Scaffold:** CrewAI

## Matching Approach

The application calculates compatibility using three main factors:

1. **Shared Courses:** Students with more courses in common receive a higher score.
2. **GPA Similarity:** Students with closer GPA values receive a higher score.
3. **Availability:** Students with overlapping available days receive a higher score.

The matching algorithm combines these factors to calculate a compatibility score and recommend potential study partners.

## Project Structure

```text
study_group_matcher/
│
├── study_group_matcher/
│   ├── app.py
│   ├── models.py
│   ├── matching.py
│   ├── crewai_agent.py
│   ├── sample_data.py
│   ├── requirements.txt
│   ├── students.db
│   ├── static/
│   └── templates/
│
└── .gitignore
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/Tejasri0528/study_group_matcher.git
cd study_group_matcher/study_group_matcher
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Initialize sample data

```bash
python sample_data.py
```

### 6. Run the application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/students` | Retrieve student information |
| GET | `/api/match/<student_id>` | Get recommended matches for a student |
| POST | `/api/match` | Retrieve matches using a student ID |
| POST | `/api/agent/suggest` | Get demo agent-based suggestions |

## Future Improvements

- Implement live CrewAI agent integration.
- Improve the matching algorithm.
- Add student registration and profile management.
- Enhance the user interface.
- Deploy the application online.

## Author

**Gaddam Teja Sri**

- [GitHub](https://github.com/Tejasri0528)
- [LinkedIn](https://www.linkedin.com/in/teja-sri-gaddam-20a03b273/)

---

*Developed as an academic project to explore student matching, backend development and database integration.*
