# Bug Tracking System

A comprehensive web-based Bug Tracking System built with Java, JSP, and MySQL for managing software development bugs, tasks, and project workflows.

## Overview

This Bug Tracking System helps development teams track and manage bugs throughout the software development lifecycle. It provides role-based access control for administrators, employees, and clients, along with comprehensive features for bug reporting, assignment, tracking, and resolution.

## Features

- **Bug Management**: Create, update, track, and resolve bugs with detailed information
- **Task Assignment**: Assign bugs and tasks to developers and team members
- **Project Management**: Organize bugs by projects and modules
- **Role-Based Access**: Different access levels for Admin, Employee, and Client roles
- **Bug Prioritization**: Set priority levels for bugs (Critical, High, Medium, Low)
- **Bug Status Tracking**: Monitor bug status through different stages
- **Client Portal**: Clients can report bugs and track their status
- **Employee Management**: Manage employee details, departments, and groups
- **Bug Snapshots**: Capture and store bug snapshots for documentation
- **Reporter Types**: Distinguish between different types of bug reporters
- **Technology & Platform Tracking**: Track project technologies and platforms

## Technology Stack

### Backend
- **Java**: Java SE 7
- **JSP/Servlets**: JavaServer Pages with Servlet API
- **JDBC**: Database connectivity

### Frontend
- **HTML/CSS**: Page structure and styling
- **JavaScript**: Client-side interactivity
- **jQuery**: DOM manipulation and AJAX
- **jQuery UI**: User interface components
- **jQuery Validation**: Form validation

### Database
- **MySQL**: Relational database management

### Server
- **Apache Tomcat**: Java Servlet Container (or any Java EE compatible server)
- **Eclipse IDE**: Development environment with Web Tools Platform (WTP)

## Prerequisites

Before running this application, ensure you have the following installed:

1. **Java Development Kit (JDK)** - Version 7 or higher
   - Download from [Oracle JDK](https://www.oracle.com/java/technologies/downloads/)
   - Set JAVA_HOME environment variable

2. **Apache Tomcat** - Version 7.x or higher
   - Download from [Apache Tomcat](https://tomcat.apache.org/download-70.cgi)

3. **MySQL Server** - Version 5.x or higher
   - Download from [MySQL Downloads](https://dev.mysql.com/downloads/mysql/)

4. **Eclipse IDE** (Optional, for development)
   - Download Eclipse IDE for Java EE Developers

5. **MySQL JDBC Driver** (mysql-connector-java)
   - Download from [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/)

## Installation & Setup

### Step 1: Clone or Download the Repository

```bash
git clone <repository-url>
cd Bug-Tracking-System-Source
```

### Step 2: Database Setup

1. Start MySQL server and create a database:

```sql
CREATE DATABASE bts;
USE bts;
```

2. Import the database schema from `btssql.txt`:

```bash
mysql -u root -p bts < btssql.txt
```

Or manually execute the SQL commands in `btssql.txt` in your MySQL client.

3. Verify the database tables were created successfully:

```sql
SHOW TABLES;
```

You should see tables like:
- client_details
- reporter_type
- role_employee
- bug_details
- project
- module
- task
- employee_details
- department
- And more...

### Step 3: Configure Database Connection

Update the database connection settings in:
`src/arthinfosoft/bts/util/DBConnection1.java`

```java
public static String url = "jdbc:mysql://localhost:3306/bts";  // Database URL
public static String driverName = "com.mysql.jdbc.Driver";     // JDBC Driver
public static String userName = "root";                        // MySQL username
public static String password = "";                            // MySQL password
```

Adjust the following parameters as needed:
- `url`: Change if using a different host, port, or database name
- `userName`: Your MySQL username
- `password`: Your MySQL password

### Step 4: Add MySQL JDBC Driver

1. Download MySQL Connector/J (JDBC Driver)
2. Copy the JAR file (e.g., `mysql-connector-java-X.X.XX.jar`) to:
   - `WebContent/WEB-INF/lib/` directory

### Step 5: Deploy to Tomcat

#### Option A: Using Eclipse

1. Open Eclipse IDE
2. Import the project: `File > Import > Existing Projects into Workspace`
3. Select the project directory
4. Right-click on the project > `Run As > Run on Server`
5. Select your Tomcat server and click Finish

#### Option B: Manual Deployment

1. Build the project to create a WAR file
2. Copy the WAR file to Tomcat's `webapps` directory
3. Start Tomcat:
   - Windows: `<TOMCAT_HOME>\bin\startup.bat`
   - Linux/Mac: `<TOMCAT_HOME>/bin/startup.sh`

#### Option C: Deploy Exploded Directory

1. Copy the entire project folder to `<TOMCAT_HOME>/webapps/`
2. Rename it to `BugTrackingSystem` (or any desired context path)
3. Start Tomcat

### Step 6: Access the Application

Open your web browser and navigate to:

```
http://localhost:8080/Bug-Tracking-System/
```

Or if you deployed with a different context path:

```
http://localhost:8080/<context-path>/
```

The login page should appear.

## Default Credentials

Based on the sample data in `btssql.txt`:

**Client Login:**
- Username: `Prashilm`
- Password: `bhovanbhai`

Note: Additional users may need to be created through the admin interface.

## Project Structure

```
Bug-Tracking-System-Source/
├── src/                              # Java source files
│   ├── com/
│   │   ├── bean/                     # JavaBeans
│   │   └── controller/               # Servlets
│   └── arthinfosoft/bts/
│       ├── bean/                     # Domain beans
│       ├── controller/               # Servlet controllers
│       │   ├── Bug_Assign/
│       │   ├── Bug_Details/
│       │   ├── Client_Details/
│       │   ├── Department/
│       │   ├── Employee_Detail/
│       │   ├── Group/
│       │   ├── Module/
│       │   ├── Project/
│       │   ├── Task/
│       │   └── ...
│       ├── dao/                      # Data Access Objects
│       └── util/                     # Utility classes
├── WebContent/                        # Web resources
│   ├── WEB-INF/
│   │   ├── web.xml                   # Deployment descriptor
│   │   └── lib/                      # Library JARs
│   ├── css/                          # Stylesheets
│   ├── js/                           # JavaScript files
│   ├── jQuery-Validation/            # jQuery validation plugin
│   ├── jquery-ui-1.10.4.custom/      # jQuery UI
│   ├── *.jsp                         # JSP pages
│   └── *.html                        # HTML pages
├── btssql.txt                        # Database schema and sample data
├── .classpath                        # Eclipse classpath
├── .project                          # Eclipse project file
└── README.md                         # This file
```

## Main Modules

1. **Bug Management**
   - Bug Details
   - Bug Assignment
   - Bug Status
   - Bug Priority
   - Bug Type
   - Bug Snapshots

2. **Project Management**
   - Projects
   - Modules
   - Project Platform
   - Project Technology

3. **Task Management**
   - Tasks
   - Task Assignment

4. **User Management**
   - Employee Details
   - Client Details
   - Departments
   - Groups
   - Roles
   - Manager-Employee Relations

5. **Administration**
   - Reporter Types
   - Status Management
   - System Configuration

## Usage

### For Administrators:
1. Log in with admin credentials
2. Manage employees, clients, and departments
3. Create and configure projects and modules
4. Assign bugs and tasks to team members
5. Monitor bug status and resolution

### For Employees:
1. Log in with employee credentials
2. View assigned bugs and tasks
3. Update bug status and add snapshots
4. Report new bugs
5. Collaborate with team members

### For Clients:
1. Log in with client credentials
2. Report new bugs
3. Track submitted bug status
4. View bug resolution updates

## Troubleshooting

### Database Connection Issues
- Verify MySQL is running
- Check database credentials in `DBConnection1.java`
- Ensure MySQL JDBC driver is in the classpath
- Verify the database name is correct

### Server Startup Issues
- Check Tomcat logs in `<TOMCAT_HOME>/logs/`
- Verify Java version compatibility
- Ensure port 8080 is not in use by another application

### Page Not Found (404)
- Verify the context path in the URL
- Check that the application deployed successfully
- Look for deployment errors in Tomcat logs

### Servlet Mapping Issues
- Review `web.xml` for correct servlet mappings
- Verify servlet class paths match package structure

## Development

### Building from Source

If you're using Eclipse:
1. Import the project
2. Configure build path
3. Add Tomcat runtime
4. Clean and build the project

### Database Schema Changes

When modifying the database:
1. Update `btssql.txt` with new schema
2. Update corresponding DAO classes
3. Update JavaBeans if needed
4. Restart the application

## Security Notes

This is an educational/demonstration project. For production use, consider:

1. **Password Security**: Implement password hashing (bcrypt, PBKDF2)
2. **SQL Injection**: Use PreparedStatements throughout
3. **Session Management**: Implement proper session timeout and validation
4. **Input Validation**: Validate and sanitize all user inputs
5. **HTTPS**: Use SSL/TLS for encrypted communication
6. **Authentication**: Implement stronger authentication mechanisms
7. **Authorization**: Enforce role-based access control consistently

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is available for educational purposes. Please check with the repository owner for specific licensing terms.

## Support

For issues, questions, or contributions, please open an issue in the repository.

## Acknowledgments

- Developed using Java EE technologies
- jQuery and jQuery UI for frontend interactivity
- MySQL for database management
