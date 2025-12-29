<div align="center">

# ❓ FAQ & Troubleshooting

### *Your burning questions answered (hopefully)*

</div>

---

## 📑 Table of Contents

- [General Questions](#-general-questions)
- [Installation & Setup](#-installation--setup)
- [Using RANTSPACE](#-using-rantspace)
- [Admin & Moderation](#-admin--moderation)
- [Technical Issues](#-technical-issues)
- [Privacy & Security](#-privacy--security)
- [Feature Requests](#-feature-requests)

---

## 🎯 General Questions

<details>
<summary><b>What is RANTSPACE?</b></summary>
<br>

**RANTSPACE** is a Flask-powered web application where you can anonymously post rants about life's frustrations. It's like a digital screaming platform with a brutalist dark aesthetic and admin moderation to keep things safe.

**Tech Stack:**
- Backend: Python + Flask
- Database: SQLite
- Frontend: HTML + CSS

</details>

<details>
<summary><b>Why does everything look so dark?</b></summary>
<br>

Because we're all dead inside.  Also, dark mode is superior and easier on the eyes at 3 AM when you're rage-typing about your printer not working.  ✨

</details>

<details>
<summary><b>Is RANTSPACE free to use? </b></summary>
<br>

Yes! RANTSPACE is completely free and open-source. You can run your own instance, modify it, or contribute to the project.

</details>

<details>
<summary><b>Who created RANTSPACE?</b></summary>
<br>

**Backend & Python:** [@willow788](https://github.com/willow788)  
**CSS & Frontend:** GitHub Copilot  
**Questionable Design Decisions:** A collaborative effort 🤝

</details>

<details>
<summary><b>What's with the Peppa Pig thing?</b></summary>
<br>

Art.  Pure art. 🎨

If you don't enter a username when posting a rant, you automatically become: 
```
"I'M PEPPA PIG, I'LL SNORT YOUR ASS!"
```

It's an easter egg.  Embrace it. 

</details>

<details>
<summary><b>Why is each like worth 2 points?</b></summary>
<br>

Because your opinion matters *that* much!  Also, check out the code comments in `app.py` for the developer's totally professional explanation: 

```python
#my app my fucknig rules
# whenever you like a rant you give me 2 likes
#fuck you if you dont like it
#my app my rules! 
```

Can't argue with that logic. 🎯

</details>

---

## 🚀 Installation & Setup

<details>
<summary><b>What are the system requirements?</b></summary>
<br>

**Minimum Requirements:**
- Python 3.x
- Flask (installed via pip)
- SQLite3 (usually comes with Python)
- A browser (any modern browser works)

**Recommended:**
- Python 3.8+
- 512MB RAM
- 100MB disk space

</details>

<details>
<summary><b>How do I install RANTSPACE? </b></summary>
<br>

**Quick Install:**

```bash
# Clone the repo
git clone https://github.com/willow788/RANTSPACE.git
cd RANTSPACE

# Navigate to code directory
cd "MAIN CODE/Python code section"

# Install Flask
pip install flask

# Run the app
python app.py
```

For detailed instructions, see the [Getting Started Guide](./Getting-Started).

</details>

<details>
<summary><b>Do I need to set up a database?</b></summary>
<br>

Nope! The SQLite database (`rants.db`) is automatically created on first run. Just start the app and you're good to go!  ✨

</details>

<details>
<summary><b>Can I use a virtual environment?</b></summary>
<br>

Absolutely! It's recommended: 

```bash
# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Mac/Linux)
source venv/bin/activate

# Install Flask
pip install flask
```

</details>

<details>
<summary><b>What port does RANTSPACE run on?</b></summary>
<br>

By default, Flask runs on **port 5000**. 

Access at: `http://localhost:5000`

To change the port, modify `app.py`:
```python
if __name__ == "__main__":
    app.run(debug=True, port=5001)  # Change to any port
```

</details>

---

## 📝 Using RANTSPACE

<details>
<summary><b>Do I need to create an account?</b></summary>
<br>

Nope!  RANTSPACE is completely anonymous. No accounts, no emails, no tracking. Just pure, unfiltered ranting. 

</details>

<details>
<summary><b>How do I post a rant?</b></summary>
<br>

1. Go to `/write` or click "Write a Rant"
2. Fill out the form:
   - **Username** (optional - leave blank to become Peppa Pig)
   - **Title** (required)
   - **Body** (required)
   - **Tags** (optional)
3. Click "Post Rant"
4. Wait for admin approval

See the [User Guide](./User-Guide) for more details! 

</details>

<details>
<summary><b>Why isn't my rant showing up?</b></summary>
<br>

All rants require **admin approval** before appearing on the homepage. This is to prevent spam, doxxing, and rule violations.

**Typical approval time:** 24-48 hours (depends on admin availability)

If your rant violates the [Community Guidelines](./Community-Guidelines), it may be rejected. 

</details>

<details>
<summary><b>Can I edit my rant after posting?</b></summary>
<br>

Not currently. Once submitted, rants cannot be edited. 

**Workaround:** Contact an admin to reject your rant, then resubmit with corrections.

*(Edit feature coming in a future update! )*

</details>

<details>
<summary><b>Can I delete my rant?</b></summary>
<br>

Not directly. Contact an admin to have your rant removed.  Provide the rant ID (from the URL).

</details>

<details>
<summary><b>How many times can I like a rant?</b></summary>
<br>

Currently, as many times as you want! There's no duplicate-like prevention (yet). Each click adds +2 to the counter.

*Spam responsibly. * 😉

</details>

<details>
<summary><b>What are tags for?</b></summary>
<br>

Tags help categorize your rant.  They're displayed on rant cards but don't currently affect search or filtering.

**Examples:**
- `work, stress, monday`
- `technology, printers, frustration`
- `traffic, commute, rage`

*(Tag filtering coming in a future update!)*

</details>

<details>
<summary><b>Is there a character limit?</b></summary>
<br>

Nope!  Rant as long as you want.  Let it all out!  📄

</details>

---

## 🔐 Admin & Moderation

<details>
<summary><b>How do I access the admin panel?</b></summary>
<br>

1. Go to `/admin`
2. Enter the admin password (set in `app.py`)
3. Click "Login"

See the [Admin Guide](./Admin-Guide) for complete documentation. 

</details>

<details>
<summary><b>Where do I set the admin password?</b></summary>
<br>

Open `app.py` and modify line 9:

```python
admin_password = "YOUR-SUPER-SECRET-PASSWORD-HERE"
```

**⚠️ Security Tips:**
- Use a strong, unique password
- Don't commit passwords to version control
- Change regularly

</details>

<details>
<summary><b>Can I have multiple admins?</b></summary>
<br>

Currently, all admins share the same password. There's no multi-user admin system yet.

*(Multi-admin support planned for future releases!)*

</details>

<details>
<summary><b>What happens to rejected rants?</b></summary>
<br>

They're permanently deleted from the database. There's no recovery or "trash" folder.

*(Undo feature coming soon!)*

</details>

<details>
<summary><b>How do I ban a user?</b></summary>
<br>

User banning isn't currently implemented since RANTSPACE is anonymous. 

*(IP-based banning planned for future releases!)*

</details>

---

## 🐛 Technical Issues

<details>
<summary><b>Flask is not installed / ModuleNotFoundError</b></summary>
<br>

**Error:**
```
ModuleNotFoundError: No module named 'flask'
```

**Solution:**
```bash
pip install flask
```

Make sure you're in the correct directory and your virtual environment is activated (if using one).

</details>

<details>
<summary><b>Port 5000 is already in use</b></summary>
<br>

**Error:**
```
OSError: [Errno 48] Address already in use
```

**Solution 1:** Change the port in `app.py`:
```python
if __name__ == "__main__":
    app.run(debug=True, port=5001)
```

**Solution 2:** Kill the process using port 5000:
```bash
# Mac/Linux
lsof -ti: 5000 | xargs kill -9

# Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

</details>

<details>
<summary><b>Database errors on startup</b></summary>
<br>

**Error:**
```
sqlite3.OperationalError: table rants already exists
```

**Solution:**
1. Stop the server
2. Delete `rants.db` (backup first if needed!)
3. Restart the app - database will be recreated

**Backup command:**
```bash
cp rants.db rants_backup.db
rm rants.db
python app.py
```

</details>

<details>
<summary><b>Template not found errors</b></summary>
<br>

**Error:**
```
jinja2.exceptions.TemplateNotFound: index.html
```

**Solution:**
Make sure you're running `app.py` from the correct directory:
```bash
cd "MAIN CODE/Python code section"
python app.py
```

Flask looks for templates in a `templates/` folder relative to `app.py`.

</details>

<details>
<summary><b>Admin login not working</b></summary>
<br>

**Symptoms:** "access denied" message

**Solutions:**
1. Check you're using the correct password from `app.py` line 9
2. Make sure there are no extra spaces in the password
3. Verify the password was saved in `app.py`
4. Restart the server after changing the password

</details>

<details>
<summary><b>Rants not appearing after approval</b></summary>
<br>

**Possible causes:**

1. **Database issue** - Check that `approved` field is set to `1`:
   ```bash
   sqlite3 rants. db
   SELECT * FROM rants WHERE id = <rant_id>;
   ```

2. **Cache issue** - Hard refresh the page (Ctrl+F5 / Cmd+Shift+R)

3. **Server error** - Check the terminal for error messages

</details>

<details>
<summary><b>CSS not loading / page looks broken</b></summary>
<br>

**Solutions:**

1. **Hard refresh:** Ctrl+F5 (Windows) or Cmd+Shift+R (Mac)
2. **Check file paths:** Ensure `templates/` directory structure is correct
3. **Clear browser cache**
4. **Check for errors** in browser console (F12 → Console tab)

</details>

<details>
<summary><b>Python version issues</b></summary>
<br>

**Error:**
```
SyntaxError: invalid syntax
```

**Solution:**
Make sure you're using Python 3.x: 
```bash
python --version  # Should show 3.x
# If not, try:
python3 app.py
```

RANTSPACE requires Python 3.x (f-strings, type hints, etc.)

</details>

---

## 🔒 Privacy & Security

<details>
<summary><b>Is RANTSPACE anonymous?</b></summary>
<br>

Yes! RANTSPACE doesn't collect: 
- Email addresses
- User accounts
- IP addresses (by default)
- Cookies (except session for admin)
- Analytics

However, your hosting provider may log IPs.  For true anonymity, use a VPN. 

</details>

<details>
<summary><b>Can admins see who posted what?</b></summary>
<br>

Admins only see what you put in the form: 
- Username (if provided)
- Title
- Body
- Tags

No IP addresses, browser info, or tracking data is stored in the database.

</details>

<details>
<summary><b>Is the admin password secure?</b></summary>
<br>

The current implementation stores the password in **plain text** in `app.py`. This is fine for personal/local use, but not recommended for production.

**Best practices:**
- Use a strong password
- Don't commit `app.py` with your password to public repos
- Consider environment variables for production: 
  ```python
  import os
  admin_password = os.getenv('ADMIN_PASSWORD', 'default-password')
  ```

</details>

<details>
<summary><b>Can someone SQL inject my database?</b></summary>
<br>

RANTSPACE uses **parameterized queries** (the `?` placeholders in SQL), which prevents SQL injection attacks.

**Example from code:**
```python
c. execute("SELECT * FROM rants WHERE id=?", (rant_id,))  # Safe! 
```

However, always keep Flask and dependencies updated for security patches.

</details>

<details>
<summary><b>Should I use this in production?</b></summary>
<br>

RANTSPACE is designed for **personal use** and **learning**. For production deployment: 

**Improvements needed:**
- [ ] Environment-based configuration
- [ ] Hashed admin passwords
- [ ] HTTPS/SSL support
- [ ] Rate limiting
- [ ] CSRF protection
- [ ] Input sanitization
- [ ] Proper session management
- [ ] Production-grade database (PostgreSQL/MySQL)

For production, consider contributing these features!  See [Contributing Guide](./Contributing).

</details>

---

## 💡 Feature Requests

<details>
<summary><b>Can I request new features?</b></summary>
<br>

Absolutely! [Open an issue](https://github.com/willow788/RANTSPACE/issues) with the "enhancement" label.

**Please include:**
- Feature description
- Use case / why it's needed
- Proposed implementation (if you have ideas)

</details>

<details>
<summary><b>What features are planned? </b></summary>
<br>

**Roadmap (tentative):**

**v2.0:**
- [ ] Edit rants after posting
- [ ] Delete own rants
- [ ] Search & filter rants
- [ ] Tag-based browsing
- [ ] Undo rant rejection (admin)
- [ ] Like prevention (1 like per user per rant)

**v3.0:**
- [ ] User accounts (optional)
- [ ] Comment system
- [ ] Upvote/downvote
- [ ] Trending rants
- [ ] Email notifications for admins

**v4.0:**
- [ ] API endpoints
- [ ] Mobile app
- [ ] Multi-language support
- [ ] Themes/customization

Want to help build these?  See [Contributing](./Contributing)!

</details>

<details>
<summary><b>Will there be a mobile app?</b></summary>
<br>

Not currently, but RANTSPACE is **mobile-responsive**!  The web interface works on phones and tablets. 

A native mobile app is on the long-term roadmap (v4.0+).

</details>

<details>
<summary><b>Can I change the color scheme?</b></summary>
<br>

Yes! The CSS uses CSS variables.  Edit any template file:

```css
:root {
  --bg0: #050505;        /* Background dark */
  --bg1: #0d0d0d;        /* Background lighter */
  --accent: #ff4d3a;     /* Accent color (red) */
  --accent2: #b23a2f;    /* Accent dark */
  --text: #f0ebe1;       /* Text color */
  --muted: #b8b1a6;      /* Muted text */
}
```

Change the hex codes to your preferred colors!

*(Full theming system planned for future releases)*

</details>

---

## 🔧 Advanced / Customization

<details>
<summary><b>How do I change the database location?</b></summary>
<br>

Edit `app.py` line 7:

```python
DB = "rants.db"  # Change to any path
```

Example:
```python
DB = "/path/to/custom/location/rants.db"
```

</details>

<details>
<summary><b>Can I use PostgreSQL instead of SQLite?</b></summary>
<br>

Yes, but it requires code modifications. You'll need to:

1. Install PostgreSQL driver:  `pip install psycopg2`
2. Replace `sqlite3` imports with `psycopg2`
3. Update connection strings
4. Modify SQL syntax (if needed)

This is an advanced task.  Consider contributing a multi-database feature!

</details>

<details>
<summary><b>How do I deploy RANTSPACE to a server?</b></summary>
<br>

**Basic deployment options:**

1. **Heroku**
2. **DigitalOcean**
3. **AWS EC2**
4. **PythonAnywhere**

**Requirements:**
- Production WSGI server (gunicorn)
- Environment variables for secrets
- HTTPS/SSL certificate
- Static file serving

*Detailed deployment guide coming soon!*

</details>

<details>
<summary><b>Can I integrate RANTSPACE with Discord/Slack?</b></summary>
<br>

Not built-in, but you could: 

1. Add webhook support in `app.py`
2. Trigger notifications on new rants
3. Send approved rants to channels

This would make a great contribution!  See [Contributing](./Contributing).

</details>

---

## 🆘 Still Need Help?

<div align="center">

<table>
<tr>
<td width="50%" align="center">

### 🐛 [Report a Bug](https://github.com/willow788/RANTSPACE/issues)
Found something broken? 

</td>
<td width="50%" align="center">

### 💬 [Ask a Question](https://github.com/willow788/RANTSPACE/discussions)
Need help or clarification?

</td>
</tr>
</table>

</div>

---

## 📚 More Resources

- 📖 [Getting Started Guide](./Getting-Started)
- 📝 [User Guide](./User-Guide)
- 🔐 [Admin Guide](./Admin-Guide)
- 📜 [Community Guidelines](./Community-Guidelines)
- 🤝 [Contributing Guide](./Contributing)

---

<div align="center">

### ❓ Can't find your answer?

**[Open an issue](https://github.com/willow788/RANTSPACE/issues)** and we'll help you out!

*"There are no stupid questions, only poorly documented code."*

[← Back to Wiki Home](./Home)

</div>