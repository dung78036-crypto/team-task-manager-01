# Database Design

Database: SQLite

Table: tasks

Fields:
- id: Integer, Primary Key
- title: String
- description: Text
- assignee: String
- status: String
- due_date: Date
- created_at: Timestamp
- updated_at: Timestamp

Task statuses:
- todo
- in_progress
- completed
