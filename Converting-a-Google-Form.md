Run a function like this in [Google App Script](https://script.google.com):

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

You need to run the function from an account that has edit access to the form you're trying to convert.

The function will loop through every [Item](https://developers.google.com/apps-script/reference/forms/item) on the form and produce a reusable output.

Copy and paste the JSON that gets logged to the console into `/jobs/input.json`.

Then, run `npm run transform-google-form` and paste `/jobs/output.json` into the correct spot in `config/forms.ts`.

Double-check that there are no dots in the generated field IDs - these have [special meaning in Formik](https://formik.org/docs/guides/arrays#nested-objects).

Easy peasy!