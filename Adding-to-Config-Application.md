## To add in a new variable
1. Go to the Design View and drag and drop into the figure. Edit field (Text) for strings, Edit field (Numeric) for floats and integers, Drop down for limited selection variables (such as booleans).
2. Then go to code view and head over to CompileButtonPushed function to add in the variable to the generation of the CSV
3. Set the a new variable to equal to the app component's value. Then add the string name of the variable to variables and the value to values. Make sure to be precise where the variable should be added into the array as to where the variable will be shown up on the CSV file.

## To add in a new variable that can change other variables requirability
1. Do the same thing as adding in a new variable
2. Add in a variable to check whether this new component is true or not. Should be at the top of the code base where properties is. Will see other variables (ex. is_parser_file_true).
3. Create a callback function for the component by going to code browser on the left and selecting the callbacks subtab. Then click on the green plus button and select the component and what the trigger should be.
4. Inside the callback function set it so that if the component value is a certain value, it will set the variable in step 2 to be true or false (I used strings for these if you want to keep consistency).
5. Make sure the callback function at the end calls the checkButton(app) for it to update the UI.
6. Then go to the checkButton function and add in an if statement to check whether the variable in step 2 is true or false. Then inside the if statement enable or disable the components that are required by this variable.
## To add in a new variable with removability
1. Do the same thing as adding in a new variable
2. When adding the variable string and variable value to the arrays, do an if statement to check to see if that app component is enabled or not. If it is add it, if not do nothing.
3. For enabling and disabling the variable, go to the checkButtons function and go to the if statement that checks to see whether the dependent variable is set to true or not. In the if statement set the enable and editable fields of the app component to 'on' or 'off' depending on the dependent variable. If the variable is not an edit field, then do not change the editable field of the app component as this will allow users to add in their own values (ex. dropdown component).

## To add in default values for variables

UPDATE THIS SECTION

## Adding tool tip to variables

UPDATE THIS SECTION