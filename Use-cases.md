## Add sale
### Preconditions
User selects the "Register sale" option in the main menu

### Main path
1. User enters date, selects salesperson, products sold and clicks on the Save button.
2. System verifies the input is valid. 
3. System redirects to the sales list view with a success message.

### Alternative path
1. User adds date, selects salesperson, products sold and clicks on the Save button.
2. System verifies the data is valid. Validation fails. System returns a message showing the fields that need to be fixed.
3. System allows user to fill the form and submit it again.

## Commissions and awards report
### Preconditions
User selects the "Comissions and awards" option in the main menu.

### Main path
1. User selects one or more salespeople, the intended timeframe and clicks on the "Generate report" button.
2. System calculates commissions and awards for the selected salespeople and shows them on screen

### Alternative path
N/A

## List sales
### Preconditions
User select the "List Sales" option in the main menu.

### Main path
1. User selects the timeframe to search and clicks on the "Search" button
2. System gathers the sales done during the intended timeframe and shows them on screen

### Alternative path
1. N/A

## Update commissions and award amounts
### Preconditions
User selects the "Update amounts" option in the main menu.

### Main path
1. User clicks on the "Modify" button that is located in the same row of amount that wants to change.
2. System shows a form where user can input the new amount.
3. User enters the new amount and clicks on the "Update" button.
4. System validates the new amount is valid and notifies user the change was saved successfully.

### Alternative path
1. User clicks on the "Modify" button that is located in the same row of amount that wants to change.
2. System shows a form where user can input the new amount.
3. User enters the new amount and clicks on the "Update" button.
4. System validates the new amount is valid. Validation fails, system notifies user with an error message.
5. System allows user correct the inputed data and try again.