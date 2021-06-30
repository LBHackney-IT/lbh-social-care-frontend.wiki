In order to retrieve all question data from a google form you will need to use [Google App Script](https://script.google.com):

1. Start a new project and remove all boilerplate code.
2. Paste in [this script](#script-reference), which will fetch and transform a Google Form and save the output to a JSON file in your Google Drive.
3. Replace "YOUR_FORM_ID_HERE" with the id found in the url of your google form. You'll need to run the function from an account that has edit access to the form you're trying to convert.
4. Paste `output.json` into `/data/flexibleForms` as a typescript file with a default export and make sure it's exported by `/config/flexibleForms/index.ts`. Rename output.json to the nameOfFile.ts .
5. Add import { Form } from './forms.types'; at the top of your file.
6. The content of the file needs to surrounded with a an object.  You will also need to remove the "" from each line. For example: 
7. You will need to add themes so that your form To do list is broken into sections/themes.
8. You will need to remove the "" from each line. Your finished form should look similar to this:

      ```const form: Form = {```
      ```id: 'face-overview-assessment-social-care',```
      ```name: 'FACE Overview Assessment (Social Care)',```
      ```steps: [```
        ```{```
          ```id: 'introduction',```
          ```name: 'Introduction',```
          ```theme: 'About you',```
          ```fields: [```
            ```{```
              ```id: 'age-band-at-time-of-assessment',```
              ```question: 'Age band at time of assessment',```
              ```hint: '',```
              ```type: 'radios',```
              ```choices: [```
                ```{```
                  ```value: '18-to-64',```
                  ```label: '18 to 64',```
                ```},```
5. Annotate each step in the form with themes, so that the task list can be correctly generated.

Double-check that there are no dots in the generated field IDs - these have [special meaning in Formik]. 
(https://formik.org/docs/guides/arrays#nested-objects).

Easy peasy!

## Supported fields

Google Forms supports some functionality that we do not. This script will import:

- Short answer
- Paragraph
- Multiple choice
- Checkboxes
- Drop-down
- Date
- Time

## Script reference

```js
// RUN THIS FUNCTION, REPLACING THE FORM ID WITH THE ONE YOU WANT TO TRANSFORM

function fetchAndTransform() {
  console.log("Fetching form...")
  const form = FormApp.openById("YOUR_FORM_ID_HERE")

  const rawFields = form.getItems().map(item => ({
    label: item.getTitle(),
    hint: item.getHelpText(),
    type: item.getType().toString(),
    choices: getChoices(item)
  }))

  transform(rawFields, form.getTitle())
}

// relate google's input types to ours
const supportedInputTypes = {
  TEXT: 'text',
  PARAGRAPH_TEXT: 'textarea',
  MULTIPLE_CHOICE: 'radios',
  CHECKBOX: 'checkboxes',
  DATETIME: 'date',
  DATE: 'date',
  LIST: 'select'
};

// grab choices for each supported field type
const getChoices = (item) => {
    if(item.getType() === FormApp.ItemType.MULTIPLE_CHOICE)
    return item.asMultipleChoiceItem()
      .getChoices()
      .map(choice => choice.getValue())

    if(item.getType() === FormApp.ItemType.LIST)
      return item.asListItem()
      .getChoices()
      .map(choice => choice.getValue())

    if(item.getType() === FormApp.ItemType.CHECKBOX)
      return item.asCheckboxItem()
      .getChoices()
      .map(choice => choice.getValue())

    return null
}

// convert questions into a string suitable as an id
const slugify = (string) => string.toLowerCase().replace(/[^a-zA-Z0-9 ]/g, "").replace(/\s/g, "-")

// trawl through the fields, find google's SECTION_HEADERS and convert them to our steps
const pullOutSteps = (allFields) => {
  let newArray = [];
  let currentStep = 0;

  // 1. handle very first field
  const firstField = allFields[0]

  if (firstField.type === 'PAGE_BREAK') {
    newArray.push({
      id: firstField.label.replace('.', ')'),
      name: firstField.label,
      fields: [],
    });
    allFields.shift()
  } else {
    newArray.push({
      id: 'first-step',
      name: 'First step',
      fields: [],
    });
  }

  // 2. handle subsequent fields
  allFields.forEach((field) => {
    if (field.type === 'PAGE_BREAK') {
      currentStep++;
      newArray.push({
        id: field.label.replace('.', ')'),
        name: field.label,
        fields: [],
      });
    } else {
        newArray[currentStep].fields.push(field);
    }
  });

  return newArray;
};

const transform = async (rawFields, formName) => {
  try {
    console.log("Transforming fields...")

    const rawSteps = pullOutSteps(rawFields);

    const steps = rawSteps.map((rawStep) => ({
      ...rawStep,
      fields: rawStep.fields
        .map((field) => {
          if (supportedInputTypes[field.type] !== undefined)
            return {
              id: field.label.replace('.', ')'),
              question: field.label,
              hint: field.hint,
              type: supportedInputTypes[field.type],
              choices: field.choices
                ? field.choices.map((choice) => ({
                    value: choice,
                    label: choice,
                  }))
                : undefined,
            };
        })
        .filter((field) => field),
    }));

    const form = {
      id: slugify(formName),
      name: formName,
      steps: steps,
    };

    DriveApp.createFile('output.json', JSON.stringify(form, null, 2))

    console.log(`✅ Form '${formName}' successfully transformed and saved to Google Drive as 'output.json'`)
  } catch (e) {
    console.error(e);
  }
};



```