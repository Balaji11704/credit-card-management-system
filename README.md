# CardVault — Credit Card Management System

A full-stack Java Web Application built with Servlets, JSP & MySQL.

## Tech Stack
- **Backend:** Java Servlets (Jakarta EE / Tomcat 10+)
- **Frontend:** JSP + Plain CSS + JS
- **Database:** MySQL 8
- **Build:** Maven

## Project Structure
```
src/main/java/com/cardvault/
  controller/   ← All Servlets
  dao/          ← Database access logic
  model/        ← POJO classes
  util/         ← DB Connection helper

src/main/webapp/
  css/          ← Stylesheets
  js/           ← Scripts
  *.jsp         ← All pages
  WEB-INF/      ← web.xml
```

## Setup Instructions

### 1. Database
- Open MySQL and run the file: `cardvault_db.sql`
- This creates the database and all 3 tables

### 2. Update DB credentials
- Open `src/main/java/com/cardvault/util/DBConnection.java`
- Update `USER` and `PASSWORD` to match your MySQL setup

### 3. Build & Deploy
- Open project in IntelliJ IDEA (it will auto-detect Maven)
- Right-click `pom.xml` → Maven → Reload
- Build → Build Artifacts → cardvault.war
- Drop `cardvault.war` into Tomcat's `webapps/` folder
- Start Tomcat and visit: http://localhost:8080/cardvault/

## Features
- ✅ Register / Login with bcrypt password hashing
- ✅ Dashboard with stats overview
- ✅ Add multiple credit cards with visual card preview
- ✅ 5 card color themes (Blue, Gold, Dark, Green, Purple)
- ✅ Record expenses and payments per card
- ✅ Balance auto-updates on every transaction
- ✅ Filter transactions by type and category
- ✅ Card detail page with full transaction history
- ✅ Profile management
- ✅ Session-based authentication
