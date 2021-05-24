**Welcome to the 326Project wiki!**

​For this project, I created a personal assignment planner that is interactive with a user to create a modifiable list in a SQL database. Using the built-in SQLite module, I started by creating a local database on the user’s computer – which will be updated and modified as the user interacts with the program.

Next, the program Creates a table through a SQL query which adds column headers. Then I added the functions that the user will interact with directly, starting with the MENU prompt function. From the MENU the user can choose to do one of five things:

1. Add a new Assignment,
2. Mark an Assignment Complete,
3. Modify an Assignment,
4. View Current Tasks,
5. Delete an Assignment.


**File Breakdown/How to run code:**

After running the code, it will first ask you to select an option from the menu using the numbers 1-5.

_Option 1_ allows you to add a new assignment to the planner with information, such as the course
name, assignment name, due date, estimated completion date, and if the assignment is completed.

_Option 2_ allows you to mark an assignment in your planner as completed. It asks for the
assignment ID which you can view through Option 4 and then it asks to confirm if you completed the assignment.

_Option 3_ allows you to change any details in the data that you inputted when you added a new assignment to the planner. It will ask for the assignment ID and then what column of the planner you want to edit within that assignment.

_Option 4_ lets you view the assignments that are on your planner. The assignment ID is what defines the assignment when trying to mark it complete or when you’re trying to edit the details.

_Option 5_ allows you to delete any of the assignments you might have added accidentally or just simply because you don’t want it in your planner anymore.


**Testing Procedure:**

Let's test this program! This tutorial will show all the different parts of the program I built.

1. Run the program

2. The program will prompt you: “What would you like to do?”

a. Enter the number 1

3. The program will begin to prompt you to add a new entry.
a. Enter ‘INST 326’
b. Enter ‘Final Project’
c. Enter ‘May 21 st ’
d. Enter ‘1 Month’
4. The program will prompt you “Is it completed?’
a. Enter ‘yes’ [YAY!]

5. The program will prompt you “Would you like to add a new entry?”
a. Enter ‘Yes’

6. The program will begin to prompt you to add a new entry.
a. Enter ‘INST 327’
b. Enter ‘Fin@l Ex@m’
c. Enter ‘May 22 nd ’
d. Enter ‘2.5 hours’

7. The program will prompt you “Is it completed?’
a. Enter ‘no’

8. The program will prompt you “Would you like to add a new entry?”
a. Enter ‘no’

9. The menu will prompt you again: “What would you like to do?”
a. Enter ‘4’
b. A view of your current list will show up:

10. The menu will prompt you again: “What would you like to do?”
a. Enter ‘2’

11. The program will prompt you: “Enter the completed Assignment ID?”
a. Enter ‘2’

12. The program will prompt you: “Are you sure you completed this assignment? (Yes/No)”
a. Enter ‘yes’

13. The menu will prompt you again: “What would you like to do?”
a. Enter ‘4’
b. A view of your current list will show up.

14. The menu will prompt you again: “What would you like to do?”
a. Enter ‘3’

15. The program will prompt you: “Enter the completed Assignment ID?”
a. Enter ‘2’

16. The program will prompt you: “What data do you want to update? : (1)Course, (2)Task
Name, (3)DueDate, (4)TimeNeeded, (5)Completed”
a. Enter ‘2’

17. The program will prompt you: “Enter Assignment Name:”
a. Enter “Final Exam”

18. The menu will prompt you again: “What would you like to do?”
a. Enter ‘4’
b. A view of your current list will show up.

19. The program will prompt you: “What would you like to do?”
a. Enter the number 1

20. The program will begin to prompt you to add a new entry.
a. Enter ‘INST326’
b. Enter ‘Project Grading’
c. Enter ‘NOW’
d. Enter ’25 mins’

21. The program will prompt you “Is it completed?’
a. Enter ‘yes’

22. The program will prompt you “Would you like to add a new entry?”
a. Enter ‘no’

23. The menu will prompt you again: “What would you like to do?”
a. Enter ‘4’
b. A view of your current list will show up.

24. The program will prompt you: “What would you like to do?”
a. Enter the number 5

25. The program will prompt you: "Enter the Assignment ID?: "
a. Enter ‘2’

26. The menu will prompt you again: “What would you like to do?”
a. Enter ‘4’
b. A view of your current list will show up.
