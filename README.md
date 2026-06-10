# JobNexus

JobNexus is an AI-assisted recruitment platform that helps employers identify suitable candidates through automated candidate ranking and profile matching.

The system combines candidate skills, experience, education, salary expectations, and relocation preferences to generate ranked recommendations for recruiters.

## Features

### Candidate Features

* Candidate registration and profile management
* Job browsing and application workflow
* Resume and profile-based evaluation

### Recruiter Features

* Recruiter login and job management
* Candidate profile review
* Automated candidate ranking

### Intelligent Candidate Ranking

* TF-IDF based skill extraction
* Cosine similarity matching
* Education compatibility scoring
* Salary expectation matching
* Location and relocation preference analysis
* Weighted ranking algorithm

## Tech Stack

* Python
* FastAPI
* Scikit-learn
* Pandas
* NumPy
* HTML
* CSS
* JavaScript
* Ngrok

## Machine Learning Approach

The ranking engine evaluates candidates using:

* Skill and experience similarity using TF-IDF vectorization
* Cosine similarity scoring
* Education requirement matching
* Salary compatibility scoring
* Location preference analysis

Final candidate rankings are generated using a weighted scoring model combining all evaluation factors.

## Project Structure

* Frontend: HTML, CSS, JavaScript
* Backend: FastAPI
* Data Processing: Pandas, NumPy
* Ranking Engine: Scikit-learn
* Data Storage: CSV Files

## Future Improvements

* MongoDB integration
* Resume parsing
* AI-powered recommendation engine
* Interview scheduling
* Email notifications
* Dashboard analytics

## Author

Kavya Duddy
