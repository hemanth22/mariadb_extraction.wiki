Welcome to the mariadb_extraction wiki!


~~~python
import mysql.connector

# Connect to MariaDB
conn = mysql.connector.connect(
    host="your_host",
    user="your_username",
    password="your_password",
    database="your_database"
)

# Create a cursor
cursor = conn.cursor()

# Specify the table name
table_name = "your_table"

# Fetch all rows from the table
query = f"SELECT * FROM {table_name};"
cursor.execute(query)

# Fetch all the rows
rows = cursor.fetchall()

# Print the column names
columns = [desc[0] for desc in cursor.description]
print(columns)

# Print the data
for row in rows:
    print(row)

# Close the cursor and connection
cursor.close()
conn.close()
~~~