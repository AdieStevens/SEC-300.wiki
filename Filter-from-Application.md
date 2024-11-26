## Lab Overview

We are going off of our last lab but instead we are connecting our pets database to our webserver instead of registration. Here our the 4 goals below: 

1. In the html page ask for: 

* Onwers name
* Cats Name
* Cats Birth

2. Capture these values and print them to console like the screenshot above and share a screenshot of your own

3. Apply input filtering to birth field and only accept values in the given date format: yyyy-mm-dd

4. Go ahead and save the results to the pets database. Don't forget to start with owner and then proceed to cats.

Here is my flask project code that completed these 4 objections: 

**App.py**

```
from flask import Flask, request, render_template, jsonify
import pymysql
from datetime import datetime

app = Flask(__name__)

# Connect to the `pets` database
db = pymysql.connect(host='10.0.17.195', user='webserver', database='pets', password='mypass')

def validate_date_format(date_str):
    """Validate if the given date is in the format yyyy-mm-dd."""
    try:
        datetime.strptime(date_str, "%Y-%m-%d")
        return True
    except ValueError:
        return False

@app.route("/submit_cat_data", methods=["POST"])
def submit_cat_data():
    data = request.get_json()
    owner_name = data.get("owner_name")
    cat_name = data.get("cat_name")
    cat_birth = data.get("cat_birth")

    # Log the received data to the console
    print(f"Received data: Owner Name: {owner_name}, Cat Name: {cat_name}, Cat Birth: {cat_birth}")

    # Validate the cat_birth field
    if not validate_date_format(cat_birth):
        error_message = "Invalid date format for cat's birthdate. Please use yyyy-mm-dd."
        print(f"Validation error: {error_message}")
        return jsonify({"error": error_message}), 400

    cursor = db.cursor()
    
    # Check if the owner exists or insert a new owner
    find_owner_sql = "SELECT id FROM owner WHERE name = %s"
    cursor.execute(find_owner_sql, (owner_name,))
    owner_result = cursor.fetchone()

    if owner_result:
        owner_id = owner_result[0]
    else:
        insert_owner_sql = "INSERT INTO owner (name) VALUES (%s)"
        cursor.execute(insert_owner_sql, (owner_name,))
        db.commit()
        owner_id = cursor.lastrowid

    # Insert the cat into the `cats` table
    insert_cat_sql = "INSERT INTO cats (name, ownerid, birth) VALUES (%s, %s, %s)"
    try:
        cursor.execute(insert_cat_sql, (cat_name, owner_id, cat_birth))
        db.commit()
        return jsonify({"message": "Cat data inserted successfully"}), 200
    except Exception as e:
        db.rollback()
        print(f"Error inserting data: {e}")
        return jsonify({"error": str(e)}), 500

@app.route("/", methods=["GET"])
def home():
    return render_template("button.html", title="Cat Database", name="Adie")
```

**button.html**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>{{title}}</title>
</head>
<body>
    <p>Welcome to Python App of {{name}}</p>
    <form id="cat-form">
    <label for="owner_name">Owner's Name:</label>
    <input type="text" id="owner_name" name="owner_name" required><br>

    <label for="cat_name">Cat's Name:</label>
    <input type="text" id="cat_name" name="cat_name" required><br>

    <label for="cat_birth">Cat's Birthdate (yyyy-mm-dd):</label>
    <input type="text" id="cat_birth" name="cat_birth" placeholder="yyyy-mm-dd" required><br>

    <input type="submit" value="Submit">
    </form>
    <br>
    <button id="test">Test Connection</button>
    <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>
    <script src="/static/js/button.js"></script>
</body>
</html>

```

**button.js**

```
$("#cat-form").submit(function(event) {
    event.preventDefault(); // Prevent default form submission
    const formData = {
        owner_name: $("#owner_name").val(),
        cat_name: $("#cat_name").val(),
        cat_birth: $("#cat_birth").val()
    };

    $.ajax({
        url: "/submit_cat_data",
        type: "post",
        contentType: "application/json",
        data: JSON.stringify(formData),
        success: function(response) {
            console.log("Data submitted successfully:", response);
            alert("Cat data submitted successfully!");
        },
        error: function(xhr) {
            console.error("Error submitting data:", xhr.responseJSON.error);
            alert("Failed to submit data: " + xhr.responseJSON.error);
        }
    });
});
```