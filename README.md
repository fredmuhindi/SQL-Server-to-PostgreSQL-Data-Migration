**About** 

This project is a data migration project that move data from Microsoft SQL Server to PostgreSQL using Python. The goal is to automate the migration process while ensuring the data remained accurate and complete.

The project involves connecting to both databases, extracting data from SQL Server, transforming it where necessary to match PostgreSQL data types, and loading it into the target database. I also developed validation checks to compare row counts, identify null values, and confirm that all records were migrated successfully.

To make the process reliable and reusable, I added logging and error handling so that any issues during migration were captured and could be resolved quickly. The solution supports migrating multiple tables with minimal manual effort and provides a repeatable approach for future database migrations.

**Key Responsibilities:**

    -Connected to SQL Server and PostgreSQL databases using Python.
    -Extracted data from SQL Server tables.
    -Converted SQL Server data types to PostgreSQL-compatible  formats.
    -Loaded data into PostgreSQL.
    -Automated migration across multiple tables.
    -Validated migrated data using row count and null value comparisons.
    -Implemented logging and exception handling.
    -Optimized migration for efficiency and reliability.

**Technologies Used:**

-Python
-SQL Server
-PostgreSQL
-SQLAlchemy
-pyodbc
-psycopg2
-pandas
-Git

**Key Outcomes:**

Successfully migrated multiple database tables from SQL Server to PostgreSQL.
Preserved data accuracy through automated validation checks.
Reduced manual migration effort with a reusable migration script.
Produced detailed migration logs for auditing and troubleshooting.