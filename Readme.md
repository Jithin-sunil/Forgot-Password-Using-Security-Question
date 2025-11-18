📘 User Registration & Forgot Password System — README

A clean and correctly formatted README.md with proper Markdown code blocks and clean layout.


---

✅ Overview

This project provides a simple PHP user system containing:

✔ User Registration Page

Fields included:

Name

Email

Contact

Address

Place

Photo Upload

Password & Confirm Password

Security Question

Security Answer


✔ Forgot Password Page

Steps:

1. Enter Email


2. Show all security questions


3. User selects a question


4. User enters the answer


5. If correct → show new password fields


6. Update password




---

🗄️ Database Structure

Below is the complete structure of tbl_user.

📌 SQL: Create tbl_user

CREATE TABLE tbl_user (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    user_name VARCHAR(255),
    user_email VARCHAR(255),
    user_contact VARCHAR(100),
    user_address TEXT,
    place_id INT,
    user_password VARCHAR(255),
    user_photo VARCHAR(255),
    security_question VARCHAR(255),
    security_answer VARCHAR(255)
);

📌 SQL: Add fields if table already exists

ALTER TABLE tbl_user
ADD security_question VARCHAR(255),
ADD security_answer VARCHAR(255);


---

🧩 Registration Page (Full Code)

Below is the complete Registration.php file.

<?php
include("../Assets/Connection/Connection.php");

if (isset($_POST["btn_submit"])) {

    $name = $_POST['txt_name'];
    $email = $_POST['txt_email'];
    $contact = $_POST['txt_contact'];
    $address = $_POST['txt_add'];
    $place = $_POST['sel_place'];
    $password = $_POST['txt_pass'];
    $re_password = $_POST['txt_repass'];

    $sec_question = $_POST['sel_question'];
    $sec_answer = $_POST['txt_answer'];

    $photo = $_FILES["file_photo"]["name"];
    $path = $_FILES["file_photo"]["tmp_name"];
    move_uploaded_file($path, "../Assets/Files/User/Photo/" . $photo);

    if ($password == $re_password) {

        $selQry = "SELECT * FROM tbl_user WHERE user_email='" . $email . "'";
        $res = $Con->query($selQry);

        if ($res->num_rows > 0) {
            echo "<script>alert('This email is already registered');</script>";
        } else {

            $insQry = "INSERT INTO tbl_user(user_name,user_email,user_contact,user_address,place_id,user_password,user_photo,security_question,security_answer)
                       VALUES('$name','$email','$contact','$address','$place','$password','$photo','$sec_question','$sec_answer')";

            if ($Con->query($insQry)) {
                echo "<script>alert('Registration Successful'); window.location='Registration.php';</script>";
            }
        }
    } else {
        echo "<script>alert('Passwords do not match');</script>";
    }
}
?>

📄 Registration Page HTML

<form action="" method="post" enctype="multipart/form-data">
<table border="1" cellpadding="5">

<tr><td>Name</td><td><input type="text" name="txt_name" required></td></tr>
<tr><td>Email</td><td><input type="email" name="txt_email" required></td></tr>
<tr><td>Contact</td><td><input type="text" name="txt_contact" required></td></tr>
<tr><td>Address</td><td><textarea name="txt_add" required></textarea></td></tr>
<tr><td>Place</td><td><input type="text" name="sel_place" required></td></tr>

<tr>
<td>Security Question</td>
<td>
<select name="sel_question" required>
<option value="">--Select Question--</option>
<option value="What is your pet's name?">What is your pet's name?</option>
<option value="What is your birthplace?">What is your birthplace?</option>
<option value="What is your favourite food?">What is your favourite food?</option>
<option value="What is your best friend's name?">What is your best friend's name?</option>
</select>
</td>
</tr>

<tr><td>Security Answer</td><td><input type="text" name="txt_answer" required></td></tr>
<tr><td>Photo</td><td><input type="file" name="file_photo" required></td></tr>
<tr><td>Password</td><td><input type="password" name="txt_pass" required></td></tr>
<tr><td>Confirm Password</td><td><input type="password" name="txt_repass" required></td></tr>

<tr>
<td colspan="2" align="center">
<input type="submit" name="btn_submit" value="Submit">
<input type="reset" value="Cancel">
</td>
</tr>

</table>
</form>


---

🔐 Forgot Password Page (Full Code)

This page works in three steps:

1. Enter Email → Check user exists


2. Show all security questions → user chooses and answers


3. If correct → show new password fields



<?php
include("../Assets/Connection/Connection.php");

$step = 1;
$email = "";

if (isset($_POST["btn_check_email"])) {
    $email = $_POST["txt_email"];
    $sel = $Con->query("SELECT * FROM tbl_user WHERE user_email='$email'");

    if ($sel->num_rows > 0) {
        $step = 2;
    } else {
        echo "<script>alert('Email not found');</script>";
    }
}

if (isset($_POST["btn_verify"])) {
    $email = $_POST["txt_email"];
    $question = $_POST["sel_question"];
    $answer = $_POST["txt_answer"];

    $sel = $Con->query("SELECT * FROM tbl_user WHERE user_email='$email' AND security_question='$question' AND security_answer='$answer'");

    if ($sel->num_rows > 0) {
        $step = 3;
    } else {
        echo "<script>alert('Incorrect question or answer');</script>";
        $step = 2;
    }
}

if (isset($_POST['btn_update'])) {
    $email = $_POST['txt_email'];
    $new = $_POST['txt_new'];
    $confirm = $_POST['txt_confirm'];

    if ($new == $confirm) {
        $Con->query("UPDATE tbl_user SET user_password='$new' WHERE user_email='$email'");
        echo "<script>alert('Password Updated'); window.location='Login.php';</script>";
    } else {
        echo "<script>alert('Passwords do not match');</script>";
        $step = 3;
    }
}
?>

📄 Forgot Password HTML

<form method="post">
<table border="1" cellpadding="5">

<!-- Step 1: Enter Email -->
<?php if ($step == 1) { ?>
<tr>
<td>Email</td>
<td>
<input type="email" name="txt_email" required>
<input type="submit" name="btn_check_email" value="Check Email">
</td>
</tr>
<?php } ?>

<!-- Step 2: Select Question + Answer -->
<?php if ($step == 2) { ?>
<input type="hidden" name="txt_email" value="<?php echo $email ?>">

<tr>
<td>Select Security Question</td>
<td>
<select name="sel_question" required>
<option value="">--Select--</option>
<option value="What is your pet's name?">What is your pet's name?</option>
<option value="What is your birthplace?">What is your birthplace?</option>
<option value="What is your favourite food?">What is your favourite food?</option>
<option value="What is your best friend's name?">What is your best friend's name?</option>
</select>
</td>
</tr>

<tr><td>Answer</td><td><input type="text" name="txt_answer" required></td></tr>

<tr>
<td colspan="2" align="center"><input type="submit" name="btn_verify" value="Verify"></td>
</tr>
<?php } ?>

<!-- Step 3: Update Password -->
<?php if ($step == 3) { ?>
<input type="hidden" name="txt_email" value="<?php echo $email ?>">

<tr><td>New Password</td><td><input type="password" name="txt_new" required></td></tr>
<tr><td>Confirm Password</td><td><input type="password" name="txt_confirm" required></td></tr>

<tr>
<td colspan="2" align="center"><input type="submit" name="btn_update" value="Update Password"></td>
</tr>
<?php } ?>

</table>



Your README.md is now fully formatted in proper Markdown, with clean:

✔ Code blocks
✔ SQL sections
✔ PHP sections
✔ Table-like layout
✔ Proper headings
✔ Readable structure

If you want:

✅ Add image screenshots
✅ Add project folder tree
✅ Add login page code
✅ Add sample SQL data
✅ Add a downloadable .md file

Just tell me — I can update it!

