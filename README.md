# 🏆 World Cup Database

Project developed as part of the **Relational Databases** certification by [freeCodeCamp](https://www.freecodecamp.org/).

A PostgreSQL database containing FIFA World Cup final round match data, built and queried entirely through Bash scripting.

---

## 🛠️ Stack

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

---

## 📁 Structure

```
worldcup-database/
├── worldcup.sql       # Full database schema and dump
├── insert_data.sh     # Bash script to insert data via psql
└── queries.sh         # SQL queries executed through Bash
```

---

## 💡 What this project demonstrates

- Relational schema design with primary and foreign keys
- Data insertion via Bash scripting with duplicate control
- SQL queries using `JOIN`, `GROUP BY`, `ORDER BY`, and aggregations (`COUNT`, `MAX`, `AVG`)
- Bash and PostgreSQL integration through `psql`

---

## 🚀 How to run locally

**Prerequisites:** PostgreSQL installed and running.

```bash
# 1. Create the database
createdb worldcup

# 2. Restore schema and data
psql -U postgres worldcup < worldcup.sql

# 3. Run the queries
bash queries.sh
```

---

## 📚 Context

Mandatory project for the freeCodeCamp **Relational Databases** certification, completed as part of my career transition into **Data Engineering**.
