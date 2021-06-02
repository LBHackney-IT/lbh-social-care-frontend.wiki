In order to retrieve all question data from a google form you will need to use [Google App Script](https://script.google.com):

1. Start a new project and remove all boilerplate code.

2. Paste in [this script](https://gist.github.com/jhackett1/9b526bf34e50c15428213733b17298b8), which will fetch and transform a Google Form and save the output to a JSON file in your Google Drive.

3. Replace "YOUR_FORM_ID_HERE" with the id found in the url of your google form. You'll need to run the function from an account that has edit access to the form you're trying to convert.

4. Paste `output.json` into `/config/flexibleForms` with a sensible name and make sure it's imported in `/config/flexibleForms/index.ts`.

Double-check that there are no dots in the generated field IDs - these have [special meaning in Formik](https://formik.org/docs/guides/arrays#nested-objects).

Easy peasy!