# Update List Item

A script to update a property in a list of objects based on a matching property value.

# Version 

1.0 Initial

# Global Script Setup
1. Create a Global Script called "UpdateListValue"
2. Add the input parameters below to the Global Script
   1. List
   2. IdentifierProperty
   3. IdentifierValue
   4. PropertyToUpdate
   5. ValueToSet
3. Add the output parameter (optional) below to the Global Script
   1. Result
4. Drag a *JavaScript* action into the script
5. Add the Javascript below unchanged into the JavaScript code property
```javascript
/* Stadium Script 1.0 https://github.com/stadium-software/utils-update-list-item */
function isNumber(str) {
    return !isNaN(str) && !isNaN(parseFloat(str));
}

let arr = ~.Parameters.Input.List || [];
let updateProperty = ~.Parameters.Input.PropertyToUpdate;
let setValue = ~.Parameters.Input.ValueToSet;
let idProperty = ~.Parameters.Input.IdentifierProperty;
let idValue = ~.Parameters.Input.IdentifierValue;

if (isNumber(idValue)) idValue = Number(idValue);

let index = arr.findIndex(item => item[idProperty] === idValue);
if (index !== -1) arr[index][updateProperty] = setValue;

return arr;
```
2. Drag a *SetValue* action into the Global Script and place it under the *JavaScript* action to get the updated List back from the script
   1. Target: = ~.Parameters.Output.Result
   2. Value: = ~.Javascript

## Usage
1. Drag the script called "UpdateListValue" into a script or event handler
2. Enter values for the script input parameters
   1. List: A List of objects, for example:
   ```json
   [{"Name": "John","Instrument": "Guitar"},{"Name": "Paul","Instrument": "Bass"},{"Name": "Ringo","Instrument": "Drums"},{"Name": "George","Instrument": "Guitar"}]
   ```
   2. IdentifierProperty: The name of a property that uniquely identifies a list item (e.g. Name)
   3. IdentifierValue: The value the property to locate (e.g. Paul)
   4. PropertyToUpdate: The name of the property to update (e.g. Instrument)
   5. ValueToSet: The new value to set (e.g. Vocals)
3. Result: The script returns the updated List of objects, for example:
```json
[{"Name": "John","Instrument": "Guitar"},{"Name": "Paul","Instrument": "Vocals"},{"Name": "Ringo","Instrument": "Drums"},{"Name": "George","Instrument": "Guitar"}]
```