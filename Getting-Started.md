<div align="center">

# 🚀 Getting Started with RANTSPACE

### *From zero to ranting in 5 minutes*

</div>

---

## 📋 Prerequisites

Before you begin, make sure you have the following installed: 

<table>
<tr>
<td width="33%" align="center">

<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="80px"/>

### Python 3.x
[Download Python](https://www.python.org/downloads/)

</td>
<td width="33%" align="center">

<img src="https://www.vectorlogo.zone/logos/pocoo_flask/pocoo_flask-icon.svg" width="80px"/>

### Flask
Install via pip

</td>
<td width="33%" align="center">

<img src="https://www.svgrepo.com/show/374094/sqlite.svg" width="80px"/>

### SQLite3
Usually pre-installed with Python

</td>
</tr>
</table>

---

## 📥 Installation

### Step 1: Clone the Repository

```bash
# Clone via HTTPS
git clone https://github.com/willow788/RANTSPACE.git

# Or via SSH
git clone git@github. com:willow788/RANTSPACE.git

# Navigate to the project
cd RANTSPACE
```

---

### Step 2: Navigate to Main Code

```bash
cd "MAIN CODE/Python code section"
```

<details>
<summary>💡 <b>Why this specific folder?</b></summary>

The main application code (`app.py`) is located in the `Python code section` directory. This is where all the Flask magic happens!

</details>

---

### Step 3: Install Dependencies

```bash
pip install flask
```

<details>
<summary>📦 <b>Using a virtual environment?  (Recommended)</b></summary>

```bash
# Create virtual environment
python -m venv venv

# Activate it (Windows)
venv\Scripts\activate

# Activate it (Mac/Linux)
source venv/bin/activate

# Now install Flask
pip install flask
```

</details>

---

### Step 4: Configure Admin Password

Open `app.py` and find line 9: 

```python
admin_password = "GIVEYOUROWNPASSWORDTHISISNOTTHEPASSWORDOFMINE"
```

Change it to your own secure password: 

```python
admin_password = "YourSuperSecretPassword123!"
```

> ⚠️ **Security Tip:** Use a strong password and never commit it to version control!

---

### Step 5: Run the Application

```bash
python app.py
```

You should see output like this:

```
 * Serving Flask app 'app'
 * Debug mode: on
 * Running on http://127.0.0.1:5000
```

---

### Step 6: Access RANTSPACE

Open your browser and navigate to:

```
http://localhost:5000
```

or

```
http://127.0.0.1:5000
```

🎉 **Congratulations! ** You're now ready to start ranting! 

---

## 🗂️ Database Initialization

The SQLite database (`rants.db`) will be automatically created on first run. No manual setup required!

### Database Schema

```sql
CREATE TABLE rants (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT,
    title TEXT,
    body TEXT,
    tags TEXT,
    likes INTEGER DEFAULT 0,
    approved INTEGER DEFAULT 0,
    created TEXT
)
```

---

## ✅ Verification Checklist

Make sure everything is working: 

- [ ] Server starts without errors
- [ ] Can access homepage at `http://localhost:5000`
- [ ] Can navigate to `/write` page
- [ ] Database file `rants.db` was created
- [ ] Admin page `/admin` prompts for password

---

## 🐛 Common Issues

<details>
<summary><b>Flask is not installed / ModuleNotFoundError</b></summary>

**Solution:**
```bash
pip install flask
```

Make sure you're in the correct directory and your virtual environment is activated (if using one).

</details>

<details>
<summary><b>Port 5000 is already in use</b></summary>

**Solution:** Change the port in `app.py`:

```python
if __name__ == "__main__":
    app.run(debug=True, port=5001)  # Use port 5001 instead
```

</details>

<details>
<summary><b>Database errors on first run</b></summary>

**Solution:** Delete `rants.db` if it exists and restart the application.  The database will be recreated automatically. 

</details>

---

## 📚 Next Steps

<table>
<tr>
<td width="33%" align="center">

### 📝 [User Guide](./User-Guide)
Learn how to use RANTSPACE

</td>
<td width="33%" align="center">

### 🔐 [Admin Guide](./Admin-Guide)
Set up moderation

</td>
<td width="33%" align="center">

### ⚙️ [Configuration](./Configuration)
Customize your instance

</td>
</tr>
</table>

---

<div align="center">

**Need more help?** Check out the [FAQ & Troubleshooting](./FAQ) page!

[← Back to Wiki Home](./Home)

</div>