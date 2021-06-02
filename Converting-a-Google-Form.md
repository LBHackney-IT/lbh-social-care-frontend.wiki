In order to retrieve all question data from a google form you will need to use [Google App Script](https://script.google.com):

1. Start a new project and remove all boilerplate code.
2. Paste in [this script](https://gist.github.com/jhackett1/9b526bf34e50c15428213733b17298b8), which will fetch and transform a Google Form and save the output to a JSON file in your Google Drive.
3. Replace "YOUR_FORM_ID_HERE" with the id found in the url of your google form. You'll need to run the function from an account that has edit access to the form you're trying to convert.
4. Paste `output.json` into `/config/flexibleForms` with a sensible name and make sure it's imported in `/config/flexibleForms/index.ts`.

Double-check that there are no dots in the generated field IDs - these have [special meaning in Formik](https://formik.org/docs/guides/arrays#nested-objects).

Easy peasy!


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
    choices: item.getType() === FormApp.ItemType.MULTIPLE_CHOICE && item.asMultipleChoiceItem()
      .getChoices()
      .map(choice => choice.getValue())
  }))

  transform(rawFields, form.getTitle())
}

// relate google's input types to ours
const supportedInputTypes = {
  TEXT: 'text',
  PARAGRAPH_TEXT: 'textarea',
  MULTIPLE_CHOICE: 'radios',
  DATETIME: 'date',
  DATE: 'date',
};

// convert questions into a string suitable as an id
const slugify = (string) => string.toLowerCase().replace(/[^a-zA-Z0-9 ]/g, "").replace(/\s/g, "-")

// trawl through the fields, find google's SECTION_HEADERS and convert them to our steps
const pullOutSteps = (allFields) => {
  let newArray = [];
  let currentStep = 0;

  allFields.forEach((field) => {
    if (field.type === !field[0] && 'PAGE_BREAK') {
      currentStep++;
      newArray.push({
        id: slugify(field.label).replace('.', ')'),
        name: field.label,
        fields: [],
      });
    } else {
      if (newArray.length !== 0) {
        newArray[currentStep].fields.push(field);
      } else {
        newArray.push({
          id: 'first-step',
          name: 'First step',
          fields: [field],
        });
      }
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
              id: slugify(field.label).replace('.', ')'),
              question: field.label,
              hint: field.hint,
              type: supportedInputTypes[field.type],
              choices: field.choices
                ? field.choices.map((choice) => ({
                    value: slugify(choice),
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

    console.log(`Form '${formName}' successfully transformed and saved to Google Drive as 'output.json'`)
  } catch (e) {
    console.error(e);
  }
};
```