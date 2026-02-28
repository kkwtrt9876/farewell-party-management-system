# 🎓 Farewell Party Management System

The Farewell Party Management System is a comprehensive, role-based platform designed to streamline the organization of university farewell events. Built with Node.js and MySQL, it facilitates seamless collaboration between junior students, teachers, and event organizers to create a memorable experience for graduating seniors.

---

## 🚀 Key Features

### 👥 Role-Based Dashboards
- **Students**: Register for the event, suggest dinner menu items, volunteer for performances, and track assigned tasks.
- **Teachers**: Complimentary registration for themselves and their family members.
- **Organizers/Managers**:
    - **Dinner Menu Team**: Manage suggestions, oversee voting, and finalize the menu while tracking the budget.
    - **Performance Team**: Accept/reject proposals, schedule rehearsals, and allocate slots.
    - **Budget Manager**: Real-time tracking of expenses across categories with automated threshold alerts.
    - **Task Manager**: Assign responsibilities (decor, venue, etc.) and monitor completion status.
    - **Invitation Team**: Design and distribute professional digital invitations.

### 🗳️ Interactive Participation
- **Democratic Menu Selection**: Students vote on menu suggestions; the most popular items are finalized for the event.
- **Performance Voting**: introduction of voting for anticipated performances to ensure a high-quality stage show.
- **Volunteer Management**: Easy signup for event tasks and stage contributions.

### 💰 Financial Management
- **Expense Tracking**: Automated recording of venue, catering, and decoration costs.
- **Trigger-Based Monitoring**: MySQL triggers and stored procedures monitor budget thresholds to prevent overspending.

---

## 🏗️ Project Structure

```bash
├── app.js              # Node.js Express server & API logic
├── package.json        # Project dependencies & scripts
├── .gitignore          # Git exclusion rules
├── public/             # Front-end assets served by Express
│   ├── css/            # Stylesheets
│   ├── images/         # Event UI captures and assets
│   └── *.html          # Interactive dashboards and forms
└── sql/                # Database layer
    └── sql_script.sql  # Database schema, triggers, & procedures
```

---

## 🛠️ Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MySQL
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla), Bootstrap 5

---

## ⚙️ Installation & Setup

### 1. Prerequisites
- Node.js installed.
- MySQL Server installed and running.

### 2. Database Configuration
1. Create a MySQL database (e.g., `hammad`).
2. Run the provided script in `sql/sql_script.sql` to initialize tables, triggers, and stored procedures.
3. Update the database credentials in `app.js` (lines 7-12):
   ```javascript
   var myconnection = mysql.createConnection({
       host: 'localhost',
       database: 'YOUR_DB_NAME',
       user: 'YOUR_USER',
       password: 'YOUR_PASSWORD'
   });
   ```

### 3. Application Setup
```bash
# Clone the repository
git clone https://github.com/yourusername/Farewell-Party-System.git
cd Farewell-Party-System

# Install dependencies
npm install

# Start the server
npm start
```
The application will be available at `http://localhost:3000`.

---

## 🤝 Contributing
Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

---

## 📄 License
This project is licensed under the MIT License.
