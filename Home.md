# VaultGS API Documentation

## Overview

VaultGS is a REST API that allows users to interact with Google Sheets as if they were a database. Users can create, read, update, and delete tables, columns, and entries in Google Sheets through this API. The API supports various operations such as creating tables and columns, reading data, updating records, and deleting entries.

## Functions

### Core Functions

1. **doPost(e)**: Entry point for POST requests.
2. **EVALUATE(data)**: Function to evaluate the body data for commands.

### CRUD Operations

#### Create

- **createTable(ss, data)**: Create a new table (sheet) in the spreadsheet.
- **createColumn(ss, data)**: Create a new column in an existing table.
- **createEntry(ss, data)**: Create a new entry (row) in an existing table.

#### Read

- **readDatabase(ss, data)**: Read the entire database.
- **readTable(ss, data)**: Read a specific table.
- **readColumn(ss, data)**: Read a specific column from a table.
- **readEntry(ss, data)**: Read a specific entry (row) from a table.

#### Update

- **updateDatabase(ss, data)**: Update the database name.
- **updateTable(ss, data)**: Update the name of a table.
- **updateColumn(ss, data)**: Update a specific column in a table.
- **updateEntry(ss, data)**: Update a specific entry (row) in a table.

#### Delete

- **deleteTable(ss, data)**: Delete a specific table from the database.
- **deleteColumn(ss, data)**: Delete a specific column from a table.
- **deleteEntry(ss, data)**: Delete a specific entry (row) from a table.

### Helper Functions

- **getDataTypeFromBackgroundColor(bgColor)**: Determines the data type from the background color.
- **formatSheet(ws)**: Formats the sheet with predefined styles.
- **getNextRowIndex(ws)**: Gets the next available row index in the sheet.
- **getNextRowIndices(ws, numIndices)**: Gets the next available row indices in the sheet.
- **isRowEmpty(ws, index)**: Checks if a row is empty.
- **areRowsEmpty(ws, indices)**: Checks if multiple rows are empty.
- **getRow(ws, index)**: Gets the data from a specific row.
- **getColumn(ws, index)**: Gets the data from a specific column.
- **clearRow(ws, index)**: Clears the data in a specific row.
- **setRow(ws, index, values)**: Sets the data in a specific row.
- **setColumn(ws, index, values)**: Sets the data in a specific column.
- **insertColumn(ws, values)**: Inserts a new column with values.
- **clearColumn(ws, index)**: Clears a specific column.
- **insertRow(ws, values)**: Inserts a new row with values.
- **columnToLetter(n)**: Converts a column index to a letter.
- **getSheet(ss, sheetName)**: Gets a specific sheet by name.
- **handleError(caughtError)**: Handles errors and returns appropriate messages.
- **parseJSON(data)**: Parses JSON data.
- **getColumnIndex(ws, columnName)**: Gets the index of a specific column.
- **outputJSON(data, status)**: Outputs data as JSON with a status code.
- **doesSheetExist(ss, sheetName)**: Checks if a sheet exists.
- **validateUniqueSheet(ss, sheetName)**: Validates if a sheet name is unique.
- **validateExistingSheet(ss, sheetName)**: Validates if a sheet exists.
- **doesColumnExist(ws, columnName)**: Checks if a column exists.
- **validateUniqueColumn(ws, columnName)**: Validates if a column name is unique.
- **validateExistingColumn(ws, columnName)**: Validates if a column exists.
- **isValidDataType(typeName)**: Checks if a data type is valid.
- **validateDataType(typeName)**: Validates if a data type is valid.
- **validateData(name, data)**: Validates data.
- **validateString(name, data)**: Validates if the data is a string.
- **validateJSON(name, data)**: Validates if the data is a JSON object.
- **validateInteger(name, data)**: Validates if the data is an integer.
- **validateFloat(name, data)**: Validates if the data is a float.
- **validateBoolean(name, data)**: Validates if the data is a boolean.
- **validateArray(name, data)**: Validates if the data is an array.
- **validateObject(name, data)**: Validates if the data is an object.
- **validatePostData(postData)**: Validates POST data.
- **validateID(index)**: Validates if the ID is valid.
- **validateEmptyIDs(ws, ids)**: Validates if the IDs are empty.
- **validateExistingIDs(ws, ids)**: Validates if the IDs exist.

## Data Types

The API supports the following data types:

1. **integer**
2. **float**
3. **boolean**
4. **string**
5. **json**

Each data type has specific background and foreground colors for formatting and validation rules for data integrity.

## Error Handling

Errors are handled using the `VaultGSError` class, which includes an error message and an error code. The `handleError` function processes these errors and returns appropriate JSON responses.

## Usage

To use the VaultGS API, send POST requests with a JSON body containing the `key`, `action`, `type`, and relevant data for the operation. The `doPost` function processes these requests and returns the appropriate response.

Example JSON request:
```json
{
    "key": "your_spreadsheet_id",
    "action": "read",
    "type": "table",
    "table": "Users"
}
```

This request reads the "Users" table from the specified spreadsheet.

### Example Function Call

```javascript
function exampleUsage() {
    var data = {
        key: "your_spreadsheet_id",
        action: "create",
        type: "table",
        table: "NewTable"
    };

    var response = VaultGS.evaluate(data);
    Logger.log(response);
}
```

This function demonstrates how to use the `evaluate` function to create a new table named "NewTable" in the specified spreadsheet.

Certainly! Below are examples of how to use the `VaultGS` API by making fetch requests to the published web app URL.

## Making Fetch Requests

### Example Setup

1. **Publish the Web App**
   - Open your Google Apps Script project.
   - Go to `Deploy > New deployment`.
   - Select `Web app` as the type.
   - Choose the `Execute as` and `Who has access` settings.
   - Click `Deploy` and copy the Web App URL.

### Fetch Requests

You can make fetch requests to your published web app URL using JavaScript. Below are examples for different CRUD operations.

#### Create a Table

```javascript
fetch('https://script.google.com/macros/s/YOUR_WEBAPP_URL/exec', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        key: 'your_spreadsheet_id',
        action: 'create',
        type: 'table',
        table: 'NewTable'
    })
})
.then(response => response.json())
.then(data => console.log(data))
.catch(error => console.error('Error:', error));
```

#### Read a Table

```javascript
fetch('https://script.google.com/macros/s/YOUR_WEBAPP_URL/exec', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        key: 'your_spreadsheet_id',
        action: 'read',
        type: 'table',
        table: 'Users'
    })
})
.then(response => response.json())
.then(data => console.log(data))
.catch(error => console.error('Error:', error));
```

#### Update a Column

```javascript
fetch('https://script.google.com/macros/s/YOUR_WEBAPP_URL/exec', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        key: 'your_spreadsheet_id',
        action: 'update',
        type: 'column',
        table: 'Users',
        column: 'Age',
        newName: 'UserAge'
    })
})
.then(response => response.json())
.then(data => console.log(data))
.catch(error => console.error('Error:', error));
```

#### Delete an Entry

```javascript
fetch('https://script.google.com/macros/s/YOUR_WEBAPP_URL/exec', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        key: 'your_spreadsheet_id',
        action: 'delete',
        type: 'entry',
        table: 'Users',
        id: 1
    })
})
.then(response => response.json())
.then(data => console.log(data))
.catch(error => console.error('Error:', error));
```

### Full CRUD Example

Here's a full example that includes creating a table, reading data, updating a column, and deleting an entry:

```javascript
const baseUrl = 'https://script.google.com/macros/s/YOUR_WEBAPP_URL/exec';
const spreadsheetId = 'your_spreadsheet_id';

// Create a new table
fetch(baseUrl, {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        key: spreadsheetId,
        action: 'create',
        type: 'table',
        table: 'NewTable'
    })
})
.then(response => response.json())
.then(data => console.log('Create Table:', data))
.then(() => {
    // Read the table
    return fetch(baseUrl, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({
            key: spreadsheetId,
            action: 'read',
            type: 'table',
            table: 'NewTable'
        })
    })
})
.then(response => response.json())
.then(data => console.log('Read Table:', data))
.then(() => {
    // Update a column
    return fetch(baseUrl, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({
            key: spreadsheetId,
            action: 'update',
            type: 'column',
            table: 'NewTable',
            column: 'Age',
            newName: 'UserAge'
        })
    })
})
.then(response => response.json())
.then(data => console.log('Update Column:', data))
.then(() => {
    // Delete an entry
    return fetch(baseUrl, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({
            key: spreadsheetId,
            action: 'delete',
            type: 'entry',
            table: 'NewTable',
            id: 1
        })
    })
})
.then(response => response.json())
.then(data => console.log('Delete Entry:', data))
.catch(error => console.error('Error:', error));
```

Replace `YOUR_WEBAPP_URL` and `your_spreadsheet_id` with the actual URL and ID of your Google Sheets. This code demonstrates how to interact with the VaultGS API through fetch requests.