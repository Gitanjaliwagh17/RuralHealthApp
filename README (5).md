# Rural Health App

A Java web application for registering patients, doctors, and administrators in a rural healthcare setting. It provides a single registration page with a role switcher and servlet-based back end that saves records to a MySQL database.

## Features

- Single-page registration form with **Patient**, **Doctor**, and **Admin** tabs
- Servlet back end for each role (`RegisterServlet`, `DoctorRegisterServlet`, `AdminRegisterServlet`)
- MySQL persistence through JDBC using prepared statements
- Responsive UI styled with Tailwind CSS (loaded from CDN)

## Tech Stack

| Layer     | Technology                              |
|-----------|-----------------------------------------|
| Language  | Java 17                                 |
| Back end  | Java Servlets (Servlet 4.0 / `javax.*`) |
| Server    | Apache Tomcat 9.0.x                     |
| Database  | MySQL                                   |
| JDBC      | MySQL Connector/J 9.6.0 (bundled)       |
| Front end | HTML, JavaScript, Tailwind CSS (CDN)    |
| IDE       | Eclipse (Dynamic Web Project)           |

## Project Structure

```
RuralHealthApp/
├── src/main/java/vw/backend/
│   ├── ConnectDB.java               # JDBC connection helper
│   ├── RegisterServlet.java         # Patient registration
│   ├── DoctorRegisterServlet.java   # Doctor registration
│   └── AdminRegisterServlet.java    # Admin registration
└── src/main/webapp/
    ├── index.html                   # Registration page
    ├── META-INF/
    └── WEB-INF/
        ├── web.xml
        └── lib/mysql-connector-j-9.6.0.jar
```

## Prerequisites

- JDK 17
- Apache Tomcat 9.0.x
- MySQL Server 8.x
- Eclipse IDE for Enterprise Java and Web Developers (or any IDE that supports Tomcat)

## Database Setup

The app connects to a database named `hospital`. Create it with the tables below, which match the columns used by the servlets:

```sql
CREATE DATABASE IF NOT EXISTS hospital;
USE hospital;

CREATE TABLE patient (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    firstName  VARCHAR(100) NOT NULL,
    lastName   VARCHAR(100) NOT NULL,
    email      VARCHAR(150) NOT NULL,
    phone      VARCHAR(20)  NOT NULL,
    password   VARCHAR(255) NOT NULL,
    gender     VARCHAR(10)  NOT NULL
);

CREATE TABLE doctor (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    name       VARCHAR(100) NOT NULL,
    email      VARCHAR(150) NOT NULL,
    password   VARCHAR(255) NOT NULL
);

CREATE TABLE admin (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    email      VARCHAR(150) NOT NULL,
    password   VARCHAR(255) NOT NULL
);
```

### Database credentials

Connection settings are currently hard-coded in `src/main/java/vw/backend/ConnectDB.java`:

```java
DriverManager.getConnection("jdbc:mysql://localhost:3306/hospital", "root", "");
```

Update the URL, username, and password to match your MySQL setup. Do not commit real credentials to the repository.

## Running the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/RuralHealthApp.git
   ```
2. In Eclipse, choose **File → Import → Existing Projects into Workspace** and select the project folder.
3. Make sure a Tomcat 9 server is configured under **Window → Preferences → Server → Runtime Environments**.
4. Start MySQL and create the database as described above.
5. Right-click the project and choose **Run As → Run on Server**, then select Tomcat 9.
6. Open `http://localhost:8080/RuralHealthApp/` in your browser.

## Usage

1. Open the registration page.
2. Pick **Patient**, **Doctor**, or **Admin** using the buttons below the form.
3. Fill in the form and click **Register**.
4. A confirmation message is shown and the record is saved in the matching database table.

## Known Limitations

This is an early-stage project. Before any real-world use, note that:

- Passwords are stored in **plain text**. Hash them (for example with bcrypt) before storing.
- The form always shows patient fields, so doctor and admin registrations ignore fields like last name and phone, and the doctor name comes from the "First Name" field.
- Only registration is implemented. There is no login, session handling, or dashboards yet.
- There is no duplicate-email check or server-side validation.
- Database credentials are hard-coded and one shared static connection is reused.
- Do not store real patient data until security and privacy requirements (such as applicable health-data regulations) have been addressed.

## Roadmap

- [ ] Login and session management
- [ ] Password hashing
- [ ] Role-specific dashboards (patient, doctor, admin)
- [ ] Appointment booking
- [ ] Externalized configuration for database credentials

## Contributing

Contributions are welcome. Please open an issue to discuss what you would like to change, then submit a pull request.

## License

No license has been specified yet. Add a `LICENSE` file to define how others may use this project.
