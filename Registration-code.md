<?php
$servername = "localhost";
$username = "root";
$password = "";
$dbname = "planet_book";

$conn = new mysqli($servername, $username, $password, $dbname);

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $fullname = $_POST['fullname'];
    $password = $_POST['password'];
    $email = $_POST['email'];
    $contact = $_POST['contact'];
    $city = $_POST['city'];
    $role = $_POST['role'];

    $sql = "INSERT INTO users (fullname, password, email, contact, city, role) VALUES ('$fullname', '$password', '$email', '$contact', '$city', '$role')";

    if ($conn->query($sql) === TRUE) {
        header("Location: login.php");
        exit();
    } else {
        echo "Error: " . $sql . "<br>" . $conn->error;
    }
}

$conn->close();
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Register || Book Universe</title>
    <style>
	 @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700&display=swap');

:root {
    --primary-color: #007bff;
    --secondary-color: #6c757d;
    --background-color: #f8f9fa;
    --card-background: #fff;
    --text-color: #212529;
    --link-hover-color: #0056b3;
}

body {
    font-family: 'Roboto', sans-serif;
    background-color: var(--background-color);
    color: var(--text-color);
    margin: 0;
    padding: 0;
}

header {
    background-color: var(--primary-color);
    color: #fff;
    padding: 20px 0;
    text-align: center;
}

header h1 {
    font-family: 'Montserrat', sans-serif;
    font-weight: 700;
    margin: 0;
}

nav {
    margin: 20px 0;
}

nav ul {
    list-style: none;
    padding: 0;
    margin: 0;
    display: inline-block;
}

nav ul li {
    display: inline;
    margin: 0 15px;
}

nav ul li a {
    color: #fff;
    text-decoration: none;
    font-family: 'Montserrat', sans-serif;
    font-weight: 400;
}

nav ul li a:hover {
    color: var(--accent-color);
    text-decoration: underline;
}

.container {
    width: 90%;
    max-width: 1200px;
    margin: 30px auto;
    flex: 1; /* Allow container to take up available space */
}

.jumbotron {
    background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
    color: #fff;
    padding: 40px;
    border-radius: 10px;
    text-align: center;
    margin-bottom: 30px;
}

.jumbotron h2 {
    font-family: 'Montserrat', sans-serif;
    font-weight: 700;
    margin: 0;
}

h3 {
    font-family: 'Roboto', sans-serif;
    font-weight: 400;
    line-height: 1.6;
    text-align: center;
}

a {
    color: var(--primary-color);
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}

.form-container {
    background: var(--card-background);
    padding: 30px;
    margin-top: 20px;
    box-shadow: 0 0 15px rgba(0, 0, 0, 0.1);
    border-radius: 10px;
}

.form-container h2 {
    margin-bottom: 20px;
    color: var(--text-color);
}

.input-box {
    margin-bottom: 20px;
}

.input-box input,
.input-box select {
    width: 100%;
    padding: 15px;
    border: 1px solid #ccc;
    border-radius: 5px;
    font-size: 16px;
}

.input-box input[type="submit"] {
    background-color: var(--primary-color);
    color: #fff;
    border: none;
    cursor: pointer;
    font-size: 16px;
    transition: background-color 0.3s;
}

.input-box input[type="submit"]:hover {
    background-color: #0056b3;
}

footer {
    background-color: var(--primary-color);
    color: #fff;
    text-align: center;
    padding: 15px 0;
    position: relative;
    bottom: 0;
    width: 100%;
    margin-top: 30px;
}

@media (max-width: 768px) {
    .header-right {
        float: none;
        text-align: center;
    }

    .header-right nav ul {
        padding: 0;
    }

    .header-right nav ul li {
        display: block;
        margin: 10px 0;
    }
}

	</style>
</head>
<body>
   <header>
        <h1>Book Universe</h1><br/>
        <nav>
            <ul>
                <li><a href="index.php">Home</a></li>
                <li><a href="login.php">Already a user ?</a></li>
                <li><a href="about_us.php">About us</a></li>
                <li><a href="contact_us.php">Contact Us</a></li>
            </ul>
        </nav>
    </header>
    <div class="container">
        <div class="form-container">
            <h2 style="text-align:center";>Registeret to Book Universe</h2>
            <form action="register.php" method="post">
                <div class="input-box">
                    <input type="text" name="fullname" placeholder="Full Name" required>
                </div>
                <div class="input-box">
                    <input type="password" name="password" placeholder="Password" required>
                </div>
                <div class="input-box">
                    <input type="email" name="email" placeholder="Email" required>
                </div>
                <div class="input-box">
                    <input type="text" name="contact" placeholder="Contact" required>
                </div>
                <div class="input-box">
                    <input type="text" name="city" placeholder="City" required>
                </div>
                <div class="input-box">
				    <label for="role">Select Role</label>
                    <select name="role" required>
					    <option value="----">----</option>
                        <option value="user">User</option>
                        <option value="author">Author</option>
						<option value="author">Admin</option>
                    </select>
                </div>
                <div class="input-box">
                    <input type="submit" value="Register">
                </div>
				<div style="text-align:center; margin-top:10px; text-color:black;">
                    <a href="login.php">Alredy a user?</a>
                </div>
            </form>
        </div>
    </div>
    <footer>
        <p>&copy; 2024 Book Universe. All rights reserved.</p>
    </footer>
	<script src="script.js"></script>
</body>
</html>

