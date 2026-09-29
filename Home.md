- "register.html" — Registration form 

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sign Up</title>
    <link rel="stylesheet" href="css/stytle.css">
</head>
<body>
    <div class="main-container">
        <div class="form-container">
            <h2>Student Registration Form</h2>
            <form action="">
        
                <div class="form-group">
                    <label for="name">Name:</label>
                    <input type="text" id="name" name="name" required>
                </div>
                <div class="form-group">
                    <label for="registartion_number">Registration Number:</label>
                    <input type="registration_number" id="regitration_number" name="registration_number" required>
                </div>
                <div class="form-group">
                    <label for="email"> Email:</label>
                    <input type="email" id="email" name="email" required>
                </div>
                <div class="form-group">
                    <label for="password">Password:</label>
                    <input type="password" id="password" name="password">
                </div>
                <div class="form-group">
                    <label for="confirm-password">Confirm password:</label>
                    <input type="password" id="confirm-password" name="confirm-password">
                </div>
                <div class="form-group">
                    <label>Year Of Study:</label>
                    <div class="radio-group">
                        <label><input type="radio" name="year" value="year1">Year1</label>
                        <label><input type="radio" name="year" value="year2">Year2</label>
                        <label><input type="radio" name="year" value="year3">Year3</label>
                        <label><input type="radio" name="year" value="year4">Year4</label>
                    </div>
                </div>
                <div class="form-group">
                    <label for="course">Course:</label>
                    <select name="course" id="course">
                        <option value="" disabled selected>Select Your course</option>
                        <option value="Computer_science">Computer Science</option>
                        <option value="Applied_computer_science">Applied Computer Science</option>
                        <option value="Software_engineering">Software Engineering</option>
                        <option value="Information_technology">Information Technology</option>
                        <option value="Computer_security">Computer Security</option>
                    </select>
                </div>
                <div class="form-group">
                    <button type="submit">Register</button>
                </div>
            </form>
        </div>

    </div>
    
</body>
</html>

- "style.css" — Styling for the form
/* form style */
.main-container{
    display: flex;
    padding: 30px;
    justify-content: center;
}

.form-container{
    width: 480px;
    padding: 50px;
    background-color: white;
    border-radius: 14px;
    box-shadow: 0 8px 24px rgba(0,0,0,0.1);
}


h2{
    margin-bottom: 20px;
    text-align: center;
    color: #333;
}

.form-group{
    margin-bottom: 10px;
}

.form-group label{
    display: block;
    color: #666;
    font-weight: 700;
}