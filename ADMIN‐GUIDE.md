<div align="center">

# 🔐 RANTSPACE Admin Guide

### *Keeping the chaos organized*

</div>

---

## 👑 Admin Overview

As an admin, you're responsible for: 
- 📋 Reviewing submitted rants
- ✅ Approving appropriate content
- ❌ Rejecting violations
- 🛡️ Maintaining community standards
- 🔒 Protecting user privacy

---

## 🔑 Access & Authentication

### Setting Your Admin Password

**Before first use**, open `app.py` and modify line 9:

```python
admin_password = "GIVEYOUROWNPASSWORDTHISISNOTTHEPASSWORDOFMINE"
```

Change to a secure password: 

```python
admin_password = "YourSuperSecretPassword123!"
```

> ⚠️ **Security Best Practices:**
> - Use a strong, unique password
> - Never commit passwords to version control
> - Change regularly
> - Don't share with unauthorized users

---

### Logging In

1. Navigate to `/admin`
2. Enter your admin password
3. Click "Login"
4. You'll be redirected to the moderation panel

**Session Management:**
- Sessions persist until browser close
- No logout button currently (close browser to logout)
- Multiple admins can use the same password

---

## 📊 Moderation Panel

### What You'll See

The admin panel displays all **unapproved** rants: 

<table>
<tr>
<td width="50%">

#### Rant Card Info: 
- 📌 **Title** - Rant headline
- 👤 **Author** - Username or Peppa Pig
- 📅 **Date** - Submission timestamp
- 📄 **Body** - Full rant text
- 🏷️ **Tags** - User-provided tags
- 👍 **Likes** - Current like count (usually 0)

</td>
<td width="50%">

#### Action Buttons:
- ✅ **Approve** - Publish to homepage
- ❌ **Reject** - Delete permanently

</td>
</tr>
</table>

---

## ✅ Approving Rants

### When to Approve

Approve rants that:
- ✅ Follow community guidelines
- ✅ Don't contain personal information
- ✅ Are about situations, not people
- ✅ Use appropriate language
- ✅ Don't threaten or harass
- ✅ Aren't spam

### Approval Process

1. Read the entire rant carefully
2. Check for violations (see checklist below)
3. Click **"Approve"** button
4. Rant appears on homepage immediately

---

## ❌ Rejecting Rants

### When to Reject

Reject rants that:
- ❌ Contain personal information (names, addresses, emails, phone numbers)
- ❌ Target specific individuals
- ❌ Include hate speech or slurs
- ❌ Contain threats or illegal content
- ❌ Are spam or promotional
- ❌ Violate community guidelines

### Rejection Process

1. Identify the violation
2. Click **"Reject"** button
3. Rant is permanently deleted from database

> ⚠️ **Warning:** Rejection is permanent! There's no undo currently.

---

## 🔍 Review Checklist

Use this checklist for every rant: 

<div style="background: rgba(255, 255, 255, 0.05); padding: 20px; border-radius: 8px;">

### 📋 Pre-Approval Checklist

- [ ] **No personal information** (names, addresses, emails, phones, social media)
- [ ] **No targeting** (specific individuals aren't named or identifiable)
- [ ] **No hate speech** (no slurs, discrimination, or bigotry)
- [ ] **No threats** (no violent or illegal threats)
- [ ] **No spam** (not repetitive or promotional)
- [ ] **Not illegal** (doesn't promote illegal activity)
- [ ] **Appropriate content** (follows community standards)

**If all boxes checked:** ✅ **APPROVE**  
**If any box unchecked:** ❌ **REJECT**

</div>

---

## 🚨 Red Flags to Watch For

### 🔴 High Priority Violations

<table>
<tr>
<td width="25%">

#### Personal Info
- Full names
- Phone numbers
- Addresses
- Emails
- Social handles

</td>
<td width="25%">

#### Targeting
- "John from accounting"
- Specific identifiers
- Doxxing attempts
- Revenge posts

</td>
<td width="25%">

#### Threats
- Violence
- Harm
- Illegal activity
- Intimidation

</td>
<td width="25%">

#### Hate Speech
- Slurs
- Bigotry
- Discrimination
- Harassment

</td>
</tr>
</table>

---

## 💡 Gray Areas & Edge Cases

### Tricky Situations

<details>
<summary><b>Company names mentioned</b></summary>
<br>

**Decision:** Usually OK for large public companies (Amazon, Google, etc.)  
**Reject if:** Combined with specific location, manager names, or identifying details

**Example:**
- ✅ "Amazon's delivery system is frustrating"
- ❌ "Amazon warehouse at 123 Main St with manager John Smith"

</details>

<details>
<summary><b>First names only</b></summary>
<br>

**Decision:** Use judgment based on context  
**Approve if:** Common name + vague situation  
**Reject if:** Paired with other identifying info

**Example:**
- ✅ "My coworker Mike always steals my lunch"
- ❌ "Mike Johnson who works in IT at XYZ Corp"

</details>

<details>
<summary><b>Profanity and strong language</b></summary>
<br>

**Decision:** Generally allowed unless it's hate speech  
**Approve:** Creative profanity, venting, strong emotions  
**Reject:** Slurs, targeted harassment, threats

</details>

<details>
<summary><b>Political or controversial topics</b></summary>
<br>

**Decision:** Allowed if it's a personal rant, not hate  
**Approve:** "I'm frustrated with [policy]"  
**Reject:** Personal attacks on individuals, hate speech

</details>

---

## 📊 Dashboard Overview

### Current Features

The admin panel currently shows:
- All pending (unapproved) rants
- Ordered by submission date (newest first)
- Full rant content
- Approve/Reject buttons

### Future Features (Coming Soon!)

- Total rant statistics
- User activity logs
- Ban list management
- Search and filter
- Bulk actions
- Rant analytics

---

## 🛠️ Admin Actions Reference

### Available Routes

| Route | Method | Purpose |
|-------|--------|---------|
| `/admin` | GET | View moderation panel (if logged in) |
| `/admin` | POST | Login authentication |
| `/admin/approve/<id>` | POST | Approve rant by ID |
| `/admin/reject/<id>` | POST | Reject rant by ID |

---

## 🔧 Database Management

### Direct Database Access

If you need to manually manage the database:

```bash
# Navigate to the Python code section
cd "MAIN CODE/Python code section"

# Open the database
sqlite3 rants.db

# View all rants
SELECT * FROM rants;

# View unapproved rants
SELECT * FROM rants WHERE approved = 0;

# View approved rants
SELECT * FROM rants WHERE approved = 1;

# Manually approve a rant
UPDATE rants SET approved = 1 WHERE id = <rant_id>;

# Delete a rant
DELETE FROM rants WHERE id = <rant_id>;

# Exit
. quit
```

> ⚠️ **Caution:** Only use direct database access if absolutely necessary!

---

## 📈 Best Practices

### Daily Admin Routine

1. **Log in regularly** - Check pending rants daily
2. **Review thoroughly** - Don't rush approvals
3. **Be consistent** - Apply rules fairly
4. **Document edge cases** - Note difficult decisions
5. **Stay updated** - Check community guidelines regularly

### Response Times

Try to maintain: 
- **< 24 hours** for standard rants
- **< 12 hours** for high-traffic periods
- **Immediate** for reported violations

---

## 🚨 Handling Violations

### Serious Violations Protocol

If you encounter serious violations (threats, illegal content, doxxing):

1. **Reject immediately**
2. **Document the violation**
3. **Save evidence** (screenshot if necessary)
4. **Report to appropriate authorities** (if applicable)
5. **Consider IP ban** (future feature)

---

## 🤝 Admin Ethics

### Guidelines for Admins

- ⚖️ **Be fair** - Apply rules consistently
- 🤐 **Respect privacy** - Don't share user info
- 🎯 **Stay neutral** - Don't let personal opinions influence decisions
- 📜 **Follow guidelines** - Stick to community standards
- 💬 **Communicate** - Be transparent about decisions

---

## ❓ FAQ for Admins

<details>
<summary><b>Can I approve my own rants?</b></summary>
<br>
Yes, but it's not recommended for transparency.  Consider having another admin review. 
</details>

<details>
<summary><b>What if I accidentally reject a good rant?</b></summary>
<br>
Currently, there's no recovery. Ask the user to resubmit.  (Undo feature coming soon!)
</details>

<details>
<summary><b>How do I handle borderline cases?</b></summary>
<br>
When in doubt, err on the side of caution and reject. Users can always resubmit with edits.
</details>

<details>
<summary><b>Can I edit rants before approving?</b></summary>
<br>
Not currently.  You can only approve or reject.  (Edit feature planned for future!)
</details>

<details>
<summary><b>How do I change the admin password?</b></summary>
<br>
Edit line 9 in `app.py` and restart the server.  All active sessions will remain valid.
</details>

---

## 🔮 Upcoming Admin Features

Features planned for future releases:
- [ ] Rant editing capabilities
- [ ] Undo rejection
- [ ] User banning/IP blocking
- [ ] Search and filter rants
- [ ] Bulk approval/rejection
- [ ] Admin activity logs
- [ ] Multiple admin accounts
- [ ] Email notifications
- [ ] Analytics dashboard

---

<div align="center">

### 🛡️ Thanks for Keeping RANTSPACE Safe!

*"With great power comes great responsibility...  and lots of questionable rants to review."*

**Questions? ** Check the [FAQ](./FAQ) or [open an issue](https://github.com/willow788/RANTSPACE/issues)

[← Back to Wiki Home](./Home)

</div>