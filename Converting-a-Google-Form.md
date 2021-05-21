In order to retrieve all question data from a google form you will need to use [Google App Script](https://script.google.com). 

Start a new project in App Script, remove all boilerplate code and paste in the function below.

Replace "ID OF GOOGLE FORM HERE" with the id found in the url of your google form. You also need to make sure you

are running the function from an account that has edit access to the form you're trying to convert.


### For most forms
```
function getListOfFields() {
  const form = FormApp.openById("ID OF GOOGLE FORM HERE")

  const types = form.getItems().map(item => ({
    label: item.getTitle(),
    hint: item.getHelpText(),
    type: item.getType().toString(),
    choices: item.getType() === FormApp.ItemType.MULTIPLE_CHOICE && item.asMultipleChoiceItem()
      .getChoices()
      .map(choice => choice.getValue())
  }))

  console.log(JSON.stringify(types))
}
```


The function will loop through every [Item](https://developers.google.com/apps-script/reference/forms/item) on the form and produce a reusable output.



### For longer forms

If you have a particularly long form the above function may truncate your output. With longer forms try the same function but with the output mapping over the types in the form.

```
const types = form.getItems().map(item => ({
    label: item.getTitle(),
    hint: item.getHelpText(),
    type: item.getType().toString(),
    choices: item.getType() === FormApp.ItemType.MULTIPLE_CHOICE && item.asMultipleChoiceItem()
      .getChoices()
      .map(choice => choice.getValue())
  }))
  types.map(type =>{console.log(JSON.stringify(type))})
}
```


Copy and paste the JSON that gets logged to the console into `/jobs/input.json`. 

If you ran the second function for a long form you will need to replace all of the timestamp info that appears in the output eg '1:25:42 PM	Info' and format the output as json. 

Run `npm run transform-google-form` and paste `/jobs/output.json` into the correct spot in `config/forms.ts`.

Double-check that there are no dots in the generated field IDs - these have [special meaning in Formik](https://formik.org/docs/guides/arrays#nested-objects).

Easy peasy!