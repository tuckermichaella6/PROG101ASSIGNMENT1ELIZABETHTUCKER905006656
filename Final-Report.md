# EDUCATION MANAGEMENT SYSTEM
## PROG101 – Principles of Programming Logic and Design
### Individual Assignment: Designing Logical Solutions for Sierra Leone Community Challenges

**Prepared by:** Melinda Khadija Sesay  
**Student ID:** To be added  
**Examiner:** Elijah Fullah  
**Semester:** 01 (September 2026 – January 2027)  
**Submission deadline:** Week 4

---

## Table of Contents
1. Introduction and Background
2. Problem Description and Community Impact
3. Proposed Solution
4. Computational Thinking Process
5. Algorithm Design
6. Pseudocode
7. Flowchart Design
8. Functional Modules and Logical Design
9. Sample Inputs, Processing and Expected Outputs
10. Sustainable Development Goal Alignment
11. Open Source Software Justification
12. Digital Public Goods Justification
13. Sierra Leone Community Impact and Sustainability
14. Testing and Validation
15. Conclusion
16. References

---

## 1. Introduction and Background
Education is important to the development of Sierra Leone. Schools need organized ways to register students, record attendance, calculate academic results and prepare reports. When these activities are handled manually, information may be difficult to organize and calculations may take time.

This project presents the logical design of an Education Management System. It is a menu-driven solution that demonstrates student registration, attendance recording, result calculation and report generation. The assignment focuses on computational thinking, algorithms, pseudocode, flowcharts, decision structures, repetition and modular design. It is a logical design exercise and does not require a complete coded application.

## 2. Problem Description and Community Impact

### 2.1 Community problem
Some schools use paper-based processes to maintain student details, attendance records and academic marks. These records can be difficult to search, update and summarize. Manual calculations can also lead to avoidable mistakes.

### 2.2 Who is affected?
- **Students:** their registration details, attendance and results need to be recorded correctly.
- **Teachers:** they need to record attendance and calculate marks.
- **School administrators:** they need organized information for monitoring and reporting.
- **Parents and guardians:** they may need clear information about student progress.

### 2.3 Why the problem exists
The problem may be caused by dependence on paper registers, limited access to simple digital tools, repeated manual calculations and the time required to search through records.

### 2.4 Community impact
A well-designed system can help schools organize student information, reduce repeated manual work and make basic academic information easier to retrieve. The proposed design is a small logical model and does not claim to replace a complete school information management system.

## 3. Proposed Solution
The proposed solution is a menu-driven Education Management System. The user selects an option, enters the requested information and receives a confirmation or calculated result.

The supplied pseudocode describes these main tasks:
1. Register a student using a name and student ID.
2. Record attendance using a student ID and attendance status.
3. Calculate results from three scores by finding the total and average.
4. Generate a report confirmation.
5. Display a thank-you message.
6. Exit the menu loop when the choice is 6.

**Scope and assumptions**
- The design handles one student's information per operation.
- A student name and student ID are entered during registration.
- Attendance status is entered by the user.
- Three scores are used for the average calculation.
- The average is calculated as total divided by three.
- A permanent database is outside the scope of this pseudocode assignment.
- The report-generation option is represented by a confirmation message in the supplied logic; a detailed report format is not yet defined.

## 4. Computational Thinking Process

### 4.1 Decomposition
The problem is divided into smaller tasks: display the menu, receive a choice, register a student, record attendance, calculate results, generate a report, validate menu choices and exit.

### 4.2 Pattern recognition
The system repeatedly accepts information, processes it and displays a result. Registration and attendance both request student identification, while result calculation follows a repeated input-and-processing pattern for three scores.

### 4.3 Abstraction
Only the information needed for the logical model is included: student name, student ID, attendance status, three scores, total, average and menu choice.

### 4.4 Algorithmic thinking
The system follows a clear sequence of steps. Selection determines which operation is performed, and a repetition structure keeps the menu available until the exit condition is reached.

## 5. Algorithm Design
1. Start the program.
2. Declare the menu choice, student name, student ID, attendance status, three scores, total and average.
3. Set the menu choice to 0.
4. While the menu choice is not 6:
   - Display the Education Management System menu.
   - Ask the user to enter a menu choice.
   - If the choice is 1, request the student name and student ID, then display a registration confirmation.
   - If the choice is 2, request the student ID and attendance status, then display an attendance confirmation.
   - If the choice is 3, request three scores, calculate the total and average, and display the average.
   - If the choice is 4, display the report-generation confirmation.
   - If the choice is 5, display the thank-you message.
   - If the choice is outside the valid range, display an invalid-option message.
5. End the program when the choice becomes 6.

**Logic check before final Flowgorithm submission:** In the supplied pseudocode, the checks for choices 4 and 5 are placed inside the choice-3 block. They should be separate menu-selection branches so that the user can select them directly. The menu should also explicitly show the number assigned to each option, including option 6 for Exit. Confirm these corrections in the final Flowgorithm file and screenshots.

## 6. Pseudocode
The submitted pseudocode is stored separately in `Pseudocode.txt` in this repository. It is the source version supplied for this project. Check the menu numbering and branch placement described in Section 5 when preparing the final Flowgorithm version.

## 7. Flowchart Design
The main flowchart should show:
1. Start.
2. Declare and initialize the required variables.
3. Display the menu.
4. Input the user's choice.
5. Use decision branches to select registration, attendance, result calculation, report generation or the relevant message.
6. Return to the menu while the choice is not 6.
7. End when the user chooses 6.

**Evidence to insert before submission**
- Screenshot 1: complete main menu flowchart.
- Screenshot 2: student registration logic.
- Screenshot 3: attendance recording logic.
- Screenshot 4: result calculation logic.
- Screenshot 5: sample program output, including an invalid menu option and exit.

## 8. Functional Modules and Logical Design

| Module | Input | Processing | Expected output |
|---|---|---|---|
| Main menu | Menu choice | Selects the requested task and repeats the menu | Selected operation or invalid-option message |
| Register student | Student name and ID | Accepts student details | Registration confirmation |
| Record attendance | Student ID and attendance status | Accepts attendance information | Attendance confirmation |
| Calculate results | Three scores | Adds scores and divides total by 3 | Total and average |
| Generate report | Menu choice | Runs the report option represented in the supplied design | Report-generation confirmation |
| Exit | Choice 6 | Ends the repetition structure | Program ends |

### 8.1 Input
The system accepts a menu choice, student details, attendance status and three scores.

### 8.2 Processing
The system checks the selected option. For result calculation, it adds the three scores and divides the total by three.

### 8.3 Output
The system displays confirmations, the calculated average, invalid-option feedback or the exit message.

### 8.4 Decision structures
IF statements are used to determine which menu operation should run and to handle invalid choices.

### 8.5 Repetition structures
The WHILE loop repeats the menu until the user enters the exit value, 6.

### 8.6 Functions and modular design
The design can be organized into separate modules for student registration, attendance recording, result calculation and report generation. Each module has one main responsibility.

## 9. Sample Inputs, Processing and Expected Outputs

### 9.1 Student registration
**Sample input:** Student name = Mariama Conteh; Student ID = STU001.  
**Expected output:** Registered successfully.

### 9.2 Attendance recording
**Sample input:** Student ID = STU001; Attendance status = Present.  
**Expected output:** Record successfully.

### 9.3 Result calculation
**Sample input:** Score 1 = 80; Score 2 = 70; Score 3 = 90.  
**Processing:** Total = 80 + 70 + 90 = 240. Average = 240 / 3 = 80.  
**Expected output:** Average = 80.

### 9.4 Report generation
**Sample input:** Menu choice = 4.  
**Expected output:** Successfully generate.

### 9.5 Invalid menu choice
**Sample input:** A number outside the valid menu range.  
**Expected output:** Invalid option message.

### 9.6 Exit
**Sample input:** Menu choice = 6.  
**Expected output:** Thank-you message and program termination.  
The final Flowgorithm menu should make option 6 visibly available as Exit.

## 10. Sustainable Development Goal Alignment
The project supports **United Nations Sustainable Development Goal 4: Quality Education**. Better organization of student registration, attendance and results can support school administration and help educational institutions manage basic information more consistently. The project is a proposed logical design and does not claim to solve all education-sector challenges.

## 11. Open Source Software Justification
If developed into a real application, an open-source approach could allow schools, students and local developers to inspect, reuse and improve the software. It could reduce dependence on a single vendor and encourage local technical contributions. A suitable open-source licence and clear attribution would be required before public release.

## 12. Digital Public Goods Justification
The system could move toward becoming a Digital Public Good if it were developed openly, documented clearly, made accessible for reuse and designed with appropriate privacy and security protections. Student records should not be published openly. Access to identifiable information should be restricted to authorized users.

## 13. Sierra Leone Community Impact and Sustainability
The intended beneficiaries are students, teachers, school administrators and parents or guardians. The design could reduce repeated manual work and make basic information easier to organize.

For long-term sustainability, a real system would need user training, maintenance, backups, clear responsibility for managing records and protection of student information. Schools should also consider electricity, device availability and internet connectivity. An offline-capable version could be considered in future development.

## 14. Testing and Validation

| Test | Sample input | Expected result | Status |
|---|---|---|---|
| Student registration | Name and STU001 | Registration confirmation | To test |
| Attendance recording | STU001, Present | Attendance confirmation | To test |
| Result calculation | 80, 70, 90 | Total 240 and average 80 | To test |
| Report option | 4 | Report-generation confirmation | To test |
| Invalid menu choice | Invalid number | Invalid-option message | To test |
| Exit | 6 | Thank-you message and program ends | To test |

Run each test in Flowgorithm and update the status only after observing the actual output.

## 15. Conclusion
The Education Management System demonstrates how programming logic can be applied to a community need in Sierra Leone. The design covers student registration, attendance recording, basic result calculation and report generation. It applies input, processing, output, selection and repetition. Before submission, the final Flowgorithm diagram and screenshots should confirm that all menu options work correctly, especially report generation and exit.

## 16. References
1. Limkokwing University of Creative Technology, Sierra Leone. (2026). *PROG101: Principles of Programming Logic and Design – Designing Logical Solutions for Sierra Leone Community Challenges*. Assignment brief, September 2026 to January 2027.
2. United Nations. (n.d.). *Sustainable Development Goal 4: Quality Education*. https://sdgs.un.org/goals/goal4
3. Open Source Initiative. (n.d.). *The Open Source Definition*. https://opensource.org/osd
4. Digital Public Goods Alliance. (n.d.). *Digital Public Goods Standard*. https://digitalpublicgoods.net/standard/

---

## Submission checklist
- [ ] Add the correct student ID and submission date.
- [ ] Insert the actual Flowgorithm screenshots in Section 7.
- [ ] Verify the menu numbering and correct the placement of options 4 and 5 in the Flowgorithm design.
- [ ] Run and record all tests in Section 14.
- [ ] Include the repository URL, Git commit history and repository screenshot in the submitted report.
- [ ] Export or save the final report in the format requested by the lecturer and print the hardcopy materials.
