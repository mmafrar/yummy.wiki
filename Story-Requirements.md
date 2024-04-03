# 1. User Authentication Module
## 1.1 Registration
> Objective: The feature allows users to create an account to access the feature.
<TABLE border="1" style="font-size: 10px;">
    <CAPTION><EM>Registration Feature</EM></CAPTION>
    <TR>
        <TH rowspan="1">Requirements
        <TH rowspan="1">User Story
        <TH rowspan="1">Acceptance Criteria
        <TH rowspan="1">Notes
    <TR>
        <TH>Registration<TD>As a new user, I want to create an account so that I can access the platform's features.<TD>

**S1: Registration Form**

* When I navigate to the registration page, I should see a form with the following fields:

1. Full Name (required)

2. Email Address (required, must be unique)

3. Password (required, minimum 6 Characters)

4. Confirm Password (required, must match the entered password)

* The form should include a "Sign Up" button.

**S2: Successful Registration**

* When I fill in all required fields with valid information and click "Sign Up", I should be redirected to the DASHBOARD Page.

**S3: Invalid Input**

* If I leave any required field empty or enter invalid data (such as an incorrect email format or insufficient password complexity), an error message should be displayed next to the respective field.

* If I enter an email address that is already registered, I should see an error message indicating that the email address is already in use.

* If I enter a password and its confirmation does not match, I should see an error message indicating that the passwords do not match.

<TD>Add Comments
    <TR>       
</TABLE>

## 1.2 Login
> Objective: The feature allows users to log in to their account and enable them to access the feature.
<TABLE border="1" style="font-size: 10px;">
    <CAPTION><EM>Login Feature</EM></CAPTION>
    <TR>
        <TH rowspan="1">Requirements
        <TH rowspan="1">User Story
        <TH rowspan="1">Acceptance Criteria
        <TH rowspan="1">Notes
    <TR>
        <TH>Registration<TD>As a User, I want to be able to login into my account so that I can access the features<TD>

**S1: Form Login**

* When I navigate to the login page, I should see a form with the following fields:

1. Email Address (required)

2. Password (required, minimum 6 Characters)

* The form should include a "Sign In" button.

**S2: Login with Valid Credential**

* When I fill in all required fields with valid information and click "Sign In", I should be redirected to the DASHBOARD Page.

**S3: Invalid Input**

* If I leave any required field empty or enter invalid data (such as an incorrect email or password, an error message should be displayed next to the respective field.

<TD>Do we need the maximum login attempt locked?
    <TR>       
</TABLE>
