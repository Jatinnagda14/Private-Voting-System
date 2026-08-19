# 🗳️ Midnight — Private Voting System

Midnight is a secure and privacy-focused online voting system designed to
allow verified users to participate in elections while protecting the privacy
of their individual votes.

The project focuses on secure authentication, anonymous voting, one-person-
one-vote enforcement, election management, candidate management, and result
generation.

> Midnight is an educational/project implementation and is not intended to
> replace government-grade election infrastructure.

---

## 📌 Short Description

Midnight is a private online voting platform where verified users can cast
their votes securely and anonymously. Administrators can create elections,
manage candidates and eligible voters, control election schedules, and view
results.

---

## 🎯 Objectives

The main objectives of Midnight are:

- Provide a secure online voting experience.
- Verify eligible voters before allowing them to vote.
- Prevent duplicate voting.
- Keep voter identity separate from ballot choices.
- Provide election and candidate management.
- Provide a simple and user-friendly interface.
- Maintain audit records for important system activities.
- Display election results after voting ends.

---

## ✨ Features

### 👤 Voter Features

- User registration and login
- Secure authentication
- Voter verification
- View available elections
- View candidate information
- Cast a vote
- One-person-one-vote enforcement
- Vote submission confirmation
- View election status
- View results after the election

### 🛡️ Privacy Features

- Anonymous ballot storage
- Separation of voter status from ballot choice
- Password hashing
- Role-based access control
- Session/token-based authentication
- Secure API communication

### 👨‍💼 Admin Features

- Admin login
- Create elections
- Update elections
- Delete/cancel elections
- Add candidates
- Update candidate information
- Manage eligible voters
- Set election start and end times
- Monitor election status
- View election results
- View system audit logs

---

## 🔐 Privacy Model

Midnight attempts to separate voter identity from the actual ballot.

Instead of storing:

    User → Candidate

the system maintains separate information:

    User → Has voted

and:

    Anonymous Ballot → Candidate

This allows the application to enforce one-person-one-vote without directly
storing the voter's identity together with their candidate selection.

For real-world elections, additional cryptographic techniques, independent
auditing, secure infrastructure, and formal election procedures would be
required.

---

## 🏗️ System Architecture

    ┌──────────────────────┐
    │      Frontend        │
    │  React / Flutter     │
    └──────────┬───────────┘
               │
               ▼
    ┌──────────────────────┐
    │      Backend API     │
    │   Node.js / Express  │
    └──────────┬───────────┘
               │
       ┌───────┴────────┐
       ▼                ▼
    ┌──────────┐    ┌──────────┐
    │ Database │    │   Auth   │
    │PostgreSQL│    │ JWT/Auth │
    └──────────┘    └──────────┘

---

## 🧑‍💻 User Roles

### Voter

A voter can:

1. Register/Login
2. Complete verification
3. View active elections
4. View candidates
5. Cast a vote
6. Receive vote confirmation
7. View results when available

### Administrator

An administrator can:

1. Login to the admin dashboard
2. Create elections
3. Add candidates
4. Manage eligible voters
5. Set election dates
6. Monitor election status
7. View results
8. Review audit logs

---

## 🗄️ Database Design

### Users

| Field | Description |
|------|-------------|
| id | Unique user ID |
| name | Voter name |
| email | User email |
| password_hash | Hashed password |
| role | Voter/Admin |
| is_verified | Verification status |
| has_voted | Voting status |
| created_at | Account creation time |

### Elections

| Field | Description |
|------|-------------|
| id | Election ID |
| title | Election title |
| description | Election description |
| start_time | Voting start time |
| end_time | Voting end time |
| status | Upcoming/Active/Closed |
| created_at | Creation time |

### Candidates

| Field | Description |
|------|-------------|
| id | Candidate ID |
| election_id | Related election |
| name | Candidate name |
| description | Candidate information |
| photo | Candidate image |

### Ballots

| Field | Description |
|------|-------------|
| id | Ballot ID |
| election_id | Related election |
| candidate_id | Selected candidate |
| created_at | Vote submission time |

The Ballots table should avoid storing a direct voter ID when anonymous
voting is required.

### Audit Logs

| Field | Description |
|------|-------------|
| id | Log ID |
| user_id | User performing action |
| action | Action performed |
| timestamp | Time of action |

---

## 🛠️ Suggested Technology Stack

### Frontend

- React.js
- HTML5
- CSS3
- JavaScript
- Tailwind CSS

### Backend

- Node.js
- Express.js

### Database

- PostgreSQL

### Authentication

- JWT
- bcrypt/Argon2 for password hashing

### Development Tools

- Git
- GitHub
- VS Code
- Postman

---

## 📁 Suggested Project Structure

    midnight/
    │
    ├── frontend/
    │   ├── src/
    │   │   ├── components/
    │   │   ├── pages/
    │   │   ├── services/
    │   │   ├── hooks/
    │   │   └── App.jsx
    │   └── package.json
    │
    ├── backend/
    │   ├── controllers/
    │   ├── routes/
    │   ├── models/
    │   ├── middleware/
    │   ├── services/
    │   ├── config/
    │   └── server.js
    │
    ├── database/
    │   └── schema.sql
    │
    ├── docs/
    │   └── architecture.md
    │
    ├── .env.example
    ├── .gitignore
    └── README.md

---

## 🔄 Voting Workflow

    Login
      ↓
    Verify Voter
      ↓
    View Active Election
      ↓
    View Candidates
      ↓
    Select Candidate
      ↓
    Confirm Vote
      ↓
    Check Voting Status
      ↓
    Store Anonymous Ballot
      ↓
    Mark Voter As Voted
      ↓
    Vote Completed

---

## 🔒 Security Considerations

The project should implement:

- HTTPS in production
- Strong password hashing
- JWT/session security
- Role-based authorization
- Input validation
- Rate limiting
- CSRF protection where applicable
- SQL injection protection
- Secure environment variables
- Database access controls
- Audit logging
- Protection against duplicate vote submission

---

## 📊 Election States

An election can have three primary states:

    UPCOMING
         ↓
       ACTIVE
         ↓
       CLOSED

### Upcoming

Users can view election information but cannot vote.

### Active

Verified eligible users can cast their vote.

### Closed

Voting is disabled and results can be displayed.

---

## 🚀 Future Enhancements

Possible future improvements include:

- Email/OTP verification
- Biometric authentication
- QR-based voter verification
- Two-factor authentication
- Encrypted backups
- Advanced audit mechanisms
- Cryptographic voting protocols
- Multi-language support
- Mobile application
- Election result visualization
- Accessibility improvements
- Blockchain-based audit trails

---

## 🎓 Project Use Case

Midnight can be used as an educational project for demonstrating:

- Web application development
- Authentication and authorization
- Database design
- Privacy-aware system design
- REST APIs
- Role-based access control
- Secure data handling
- Election management
- Admin dashboard development

It is particularly suitable for:

- College projects
- Final-year projects
- Hackathons
- Software engineering demonstrations
- Database projects
- Cybersecurity demonstrations

---

## ⚠️ Disclaimer

Midnight is an educational project designed to demonstrate concepts related
to secure and privacy-focused online voting.

It should not be used for government elections, legally binding elections,
or other high-stakes elections without extensive security review, formal
verification, independent auditing, and appropriate legal and operational
controls.

---

## 📄 License

This project can be released under the MIT License.

---

## 👨‍💻 Author

Developed as a privacy-focused voting system project.

Project Name: **Midnight — Private Voting System**
