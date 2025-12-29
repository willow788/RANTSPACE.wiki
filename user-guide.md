<div align="center">

# 📝 RANTSPACE User Guide

### *How to unleash your inner rage responsibly*

</div>

---

## 🗺️ Navigation Overview

<table>
<tr>
<td width="25%" align="center">

### 🏠 Home
**Route:** `/`

Browse all approved rants

</td>
<td width="25%" align="center">

### ✍️ Write
**Route:** `/write`

Create a new rant

</td>
<td width="25%" align="center">

### 👁️ View
**Route:** `/rant/<id>`

Read individual rants

</td>
<td width="25%" align="center">

### 🔐 Admin
**Route:** `/admin`

Moderate rants

</td>
</tr>
</table>

---

## 📝 Writing a Rant

### Step-by-Step Guide

**1️⃣ Navigate to the Write Page**

Click the **"Write a Rant"** button or go to `/write`

**2️⃣ Fill Out the Form**

<table>
<tr>
<td width="30%"><b>Field</b></td>
<td width="70%"><b>Description</b></td>
</tr>
<tr>
<td>👤 <b>Username</b></td>
<td>Optional. Leave blank to become <b>Peppa Pig</b> 🐷</td>
</tr>
<tr>
<td>📌 <b>Title</b></td>
<td>Required. What are you ranting about?</td>
</tr>
<tr>
<td>📄 <b>Body</b></td>
<td>Required.  Let it all out!  No character limit.</td>
</tr>
<tr>
<td>🏷️ <b>Tags</b></td>
<td>Optional.  Comma-separated tags (e.g., "work, stress, monday")</td>
</tr>
</table>

**3️⃣ Submit Your Rant**

Click **"Post Rant"** and wait for admin approval! 

---

### ✨ Example Rant

```
Username: Anonymous Ranter
Title: Why do printers exist?
Body: I just want to print ONE document. ONE. But no, 
      the printer needs to update, recalibrate, sacrifice 
      a goat to the tech gods, and then tell me it's out 
      of cyan when I'm printing in BLACK AND WHITE!!! 
Tags: technology, frustration, printers
```

---

## ⚠️ Community Guidelines

> **IMPORTANT:** Please read before posting! 

<div style="background:  rgba(255, 77, 58, 0.1); border-left: 4px solid #ff4d3a; padding: 15px; border-radius: 5px;">

### ❌ DO NOT: 
- Post anyone's personal or sensitive information (names, addresses, emails, phone numbers, etc.)
- Doxx, harass, or target specific individuals
- Include illegal content or threats

### ✅ DO: 
- Keep it anonymous and focus on the situation
- Rant about general frustrations
- Use creative language
- Remember: rant responsibly

**⚖️ Violators will have their posts removed and may be banned from the platform.**

</div>

---

## 👍 Liking Rants

### The Double-Like System

When you like a rant, the author gets **+2 likes** instead of +1! 

**Why? ** Because your opinion matters that much.  My app, my rules!  🎯

### How to Like

1. Click on any rant to view it
2. Scroll to the bottom
3. Click the **"Like"** button
4. Watch those numbers go up by 2!  📈

> 💡 **Pro Tip:** You can like a rant multiple times (currently). Spam responsibly!

---

## 🔍 Browsing Rants

### Homepage Features

The homepage displays all **approved** rants in reverse chronological order (newest first).

Each rant card shows:
- 📌 **Title**
- 👤 **Author** (or Peppa Pig)
- 📅 **Date Posted**
- 👍 **Like Count** (remember, these are doubled!)
- 🏷️ **Tags** (if any)
- 📄 **Preview** of the body

### Viewing Full Rants

Click on any rant card to view the complete rant with: 
- Full body text
- All metadata
- Like button
- Timestamp

---

## 🎨 Understanding the Interface

### Color Scheme

<table>
<tr>
<td width="25%" align="center" style="background:  #ff4d3a; color: white;">
<b>Accent Red</b><br>#ff4d3a
</td>
<td width="25%" align="center" style="background:  #b23a2f; color: white;">
<b>Accent Dark</b><br>#b23a2f
</td>
<td width="25%" align="center" style="background: #0d0d0d; color: white;">
<b>Background</b><br>#0d0d0d
</td>
<td width="25%" align="center" style="background: #f0ebe1; color: black;">
<b>Text</b><br>#f0ebe1
</td>
</tr>
</table>

### Design Elements

- **Brutalist Aesthetic** - Bold, minimal, functional
- **Dark Mode Only** - Easy on the eyes
- **Gradient Overlays** - Subtle depth and texture
- **Monospace Fonts** - For metadata and dates

---

## 🎯 Tips for Great Rants

<table>
<tr>
<td width="50%">

### ✅ Good Rants
- Specific situations
- Creative language
- Relatable frustrations
- Good storytelling
- Appropriate length

</td>
<td width="50%">

### ❌ Bad Rants
- Personal attacks
- Doxxing
- Illegal content
- Spam
- One-word posts

</td>
</tr>
</table>

---

## 📱 Mobile Experience

RANTSPACE is responsive and works on mobile devices!  The interface adapts to smaller screens while maintaining the brutalist aesthetic.

---

## 🔔 Approval Process

### How It Works

1. You submit a rant
2. It's stored in the database with `approved = 0`
3. An admin reviews it in the moderation panel
4. If approved, it appears on the homepage
5. If rejected, it's deleted

> ⏱️ **Approval Time:** Depends on admin activity.  Be patient!

---

## 🎭 Easter Eggs

### Peppa Pig Username

Leave the username field blank and you'll automatically become: 

```
"I'M PEPPA PIG, I'LL SNORT YOUR ASS!"
```

### Code Comments

Check out `app.py` for some... *colorful* developer commentary about the 2x like system!  👀

---

## 📊 Rant Statistics

Currently, RANTSPACE displays: 
- Total likes (remember:  doubled!)
- Post date and time
- Author information

*More stats coming in future updates!*

---

## 🆘 Need Help?

<table>
<tr>
<td width="50%" align="center">

### ❓ [FAQ](./FAQ)
Common questions answered

</td>
<td width="50%" align="center">

### 🐛 [Report Issues](https://github.com/willow788/RANTSPACE/issues)
Found a bug? Let us know!

</td>
</tr>
</table>

---

<div align="center">

**Happy Ranting!  🔥**

[← Back to Wiki Home](./Home)

</div>