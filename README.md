Project Report: Voter Verification System in Python
Student Details
•	Name: Ashesh Nath Yadav
•	Registration Number: 25BSA10068
•	Institution: VIT Bhopal
•	Supervisor: Professor Santosh Kumar
________________________________________
1. Introduction
This project simulates a voting verification system used by the Election Commission of India to authenticate voters before they cast their votes. The system verifies voter eligibility based on age and validates the EPIC number along with the first letter of the voter's name against predefined valid data. It ensures only legally eligible and authenticated voters proceed further.
________________________________________
2. Objectives
•	To implement a basic voter verification system using Python.
•	To illustrate the use of input/output, conditionals, and dictionary data structures in Python.
•	To validate voter age criterion (18 years or above).
•	To authenticate voter credentials via EPIC number and matching name initials.
•	To enhance understanding of programming logic for electoral applications.
________________________________________
3. Tools and Technologies Used
•	Python 3 programming language
•	Command line or any Python IDE for running the script
________________________________________
4. System Description
The system prompts the voter to enter their name, the first letter of their name, and their age. If the voter’s age is 18 or above, they are considered eligible to vote. Subsequently, they must enter their EPIC number (a unique voter ID). The system then checks if this EPIC number exists in a predefined dictionary and whether the first letter of the voter's name matches the allowed letters for that EPIC number. Upon successful verification, the system displays voter details including voting booth location, ward number, and voting date.
________________________________________
5. Data Description
Variable	Type	Description
name	String	Full name of the voter
n	Char	First letter of the voter's name (lowercase)
age	Int	Age of the voter
EPIC_NO	Int	Unique Electoral Photo Identity Card number
valid_voters	Dict	Dictionary mapping EPIC_NO to a tuple of ([allowed letters], booth location, ward, voting date)
________________________________________
6. Methodology and Workflow
•	Gather input from the user.
•	Check age eligibility.
•	If eligible, prompt for EPIC_NO.
•	Verify EPIC_NO exists.
•	Check if first letter of name matches allowed set for EPIC_NO.
•	If verified, display success message and voting details; otherwise display error messages.
•	If underage, display ineligibility message.
________________________________________
7. Pseudocode
text
START

INPUT name
INPUT first letter of name (lowercase)
INPUT age

DISPLAY Election Commission header and welcome message

IF age >= 18 THEN
    DISPLAY "You are eligible to vote."
    INPUT EPIC_NO
    
    DEFINE valid_voters dictionary
    
    IF EPIC_NO in valid_voters THEN
        EXTRACT allowed_letters, place, ward, date
        
        IF first letter in allowed_letters THEN
            DISPLAY successful verification and details
        ELSE
            DISPLAY "Invalid voter: First letter does not match EPIC NO."
    ELSE
        DISPLAY "Invalid EPIC NO."
ELSE
    DISPLAY "You are not eligible to vote."

DISPLAY thank you message

END
________________________________________
8. Code Implementation
python
name = input("Enter your name: ")
n = input("Enter the first letter of your name : ").lower()
age = int(input("Enter your age: "))

print("   ")
print("**ELECTION COMMISSION OF INDIA**")
print("   ")
print(" Welcome,", name)
print(" Your age is:", age)
print(" Your verification is being processed...")

if age >= 18:
    print(" You are eligible to vote.")
    EPIC_NO = int(input(" Enter your EPIC NO (1 to 7): ")) 
    valid_voters = {
        1: (['a', 'b', 'c', 'd'], "Akbarpur", 12, "21.12.2025"),
        2: (['e', 'f', 'g', 'h'], "Ayodhya", 24, "25.12.2025"),
        3: (['i', 'j', 'k', 'l'], "Gomtinagar", 32, "28.12.2025"),
        4: (['m', 'n', 'o', 'p'], "Chinahat", 25, "29.12.2025"),
        5: (['q', 'r', 's', 't'], "Aisbagh", 54, "30.12.2025"),
        6: (['u', 'v', 'w', 'x'], "Hazratganj", 18, "31.12.2025"),
        7: (['y', 'z'], "Rajajipuram", 40, "01.01.2026"),
    }
    if EPIC_NO in valid_voters:
        letters, place, ward, date = valid_voters[EPIC_NO]
        if n in letters:
            print(f" Verification successful. You are a valid voter, {name}, with EPIC NO: {EPIC_NO}.")
            print(f" Place of voting booth: {place}")
            print(f" Ward no.: {ward}")
            print(f" Date of voting: {date}")
        else:
            print(" Invalid voter: First letter does not match EPIC NO.")
    else:
        print(" Invalid EPIC NO.")
else:
    print(" You are not eligible to vote.")
print("\n**THANK YOU FOR VISITING ELECTION COMMISSION OF INDIA**")
print("                **HAVE A NICE DAY**   ")
________________________________________
9. Flowchart and Workflow Diagrams
•	The workflow starts with receiving user inputs and continues with decision making at each verification step.
•	The flowchart details branches for age check, EPIC_NO validation, and letter matching.
•	(Add your uploaded screenshots of workflows and flowcharts here to support this explanation.)
________________________________________
10. Results
The program successfully verifies user inputs and confirms voter eligibility. It produces appropriate success messages or warnings if validation fails. This ensures that only authenticated voters proceed for voting.
________________________________________
11. Conclusion
This project demonstrates a simple, yet effective voter verification system that highlights the importance of age verification and unique voter identification in elections. It serves as a basic example for further development into a full-fledged electronic voting system.
________________________________________
12. Future Work
•	Integration with live voter databases for real-time verification.
•	Inclusion of biometric authentication features.
•	Development into a web-based or mobile application for ease of access.
________________________________________
13. References
•	Python official documentation for input, output, and dictionaries.
•	Election Commission of India guidelines on voter identification.
•	Various online resources on programming voting systems.

# ashesh
