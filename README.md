# Intelligence Based Pollution Free Mission (IBPFM)

IBPFM is a web application aimed at spreading awareness about environmental pollution, educating users, and providing a platform to report polluted areas. 

## Project Structure

The project is built using standard web technologies:
- **Frontend:** HTML, CSS, JavaScript (Vanilla)
- **Backend:** PHP (for handling reports)
- **Database:** MySQL

### Key Files:
- `Index.html`: The home page of the application, showing the most polluted city in India via an API.
- `report.html`: The page where users can submit a report about a polluted area. It uses a form protected by Google reCAPTCHA.
- `submit_report.php`: The backend script that processes form submissions from `report.html` and saves them to the MySQL database.
- `view-reports.php`: An administrative page that lists all the reports submitted by users, pulling data from the MySQL database.
- `success.html`: The page users are redirected to after successfully submitting a report.

## Prerequisites

To run this project locally, you will need a local server stack that supports PHP and MySQL. We recommend using **XAMPP**, **WAMP**, or **MAMP**.

1. Download and install [XAMPP](https://www.apachefriends.org/index.html).
2. Ensure you have an active internet connection for the Google reCAPTCHA and AQI API to work properly.

## Setup and Running the Project

### 1. Start your local server
Open your XAMPP/WAMP Control Panel and start the **Apache** and **MySQL** services.

### 2. Set up the Database
1. Open your web browser and go to `http://localhost/phpmyadmin/`.
2. Click on **New** to create a new database.
3. Name the database **`reports_db`** and click Create.
4. Select the `reports_db` database from the left sidebar, go to the **SQL** tab, and run the following query to create the necessary table:

```sql
CREATE TABLE reports (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    address VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 3. Move the Project Files
1. Copy the entire `IBPFM-main` project folder.
2. Navigate to your local server's root directory:
   - For **XAMPP**: `C:\xampp\htdocs\`
   - For **WAMP**: `C:\wamp\www\`
3. Paste the project folder there.

### 4. Run the Project
1. Open your web browser.
2. Navigate to: `http://localhost/IBPFM-main/Index.html` (Adjust the path if you renamed the folder).
3. The project should now be running correctly.

## Verifying the Setup
- **API Test**: On the Home page (`Index.html`), you should see "Today's Most Polluted City in India" load dynamically.
- **Reporting Flow**: Navigate to the Report page (`report.html`), fill out the form, complete the reCAPTCHA, and click SUBMIT. You should be redirected to `success.html`.
- **Database Test**: Navigate to `http://localhost/IBPFM-main/view-reports.php` to see the report you just submitted displayed in the table.

## Notes
- The `report.html` file originally had a button wrapped in an anchor tag which would skip the PHP submission script. This has been fixed to use a proper `<form action="submit_report.php" method="POST">`.
- To receive emails correctly via the `view-reports.php` dashboard, ensure your local email client is configured to handle `mailto:` links.
