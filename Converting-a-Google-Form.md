In order to retrieve all question data from a google form you will need to use [Google App Script](https://script.google.com). 

Start a new project in App Script and remove all boilerplate code.

**Use [this script](https://gist.github.com/jhackett1/9b526bf34e50c15428213733b17298b8) to fetch and transform a Google Form and save the output to a JSON file in your Google Drive, in one step.**

Replace "ID OF GOOGLE FORM HERE" with the id found in the url of your google form. You also need to make sure you are running the function from an account that has edit access to the form you're trying to convert.

Then, paste `output.json` into the correct spot in `config/forms.ts`.

Double-check that there are no dots in the generated field IDs - these have [special meaning in Formik](https://formik.org/docs/guides/arrays#nested-objects).

Easy peasy!