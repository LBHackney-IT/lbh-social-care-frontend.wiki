This app can be thought of as a flexible, generic form builder.

Forms are defined in `/config/flexibleForms`.

A form consists of:

- **themes**, which group steps together
- **steps**, which group fields together into sections that users can complete in any order from a common task list
- **fields**, must have a question and input type (text, textarea, radio buttons, checkboxes and so on). You can also define custom error messages, hint text, whether the field should show up conditionally and similar
- **subfields**, which are only relevant for repeater group fields

You can see all the available customisations in `/config/forms.types.ts`.

A very simple form might look like:

```js
{
  id: "example-form",
  name: "Example form",
  steps: [
    {
      id: "example-section",
      theme: "Example theme",
      name: "Example section",
      fields: [
        {
          id: "example-field",
          question: "What is your name?",
          type: "text"
        }
      ]
    }
  ]
}
```

Most forms will be based around a task list, but this particular form only has a single step, so the task list will be automatically skipped.

This functionality builds on what's available in the [core social care frontend](https://github.com/LBHackney-IT/lbh-social-care-frontend/tree/main/docs/formBuilder), adding things like:

- completion in any order from a central task list
- database-backed autosave, so forms in progress can be seen by collaborators
- repeater group fields, named by analogy with [ACF](https://www.advancedcustomfields.com/resources/repeater/), which allow an arbitrary collection of subfields to be repeated, like "key contacts" or "addresses"

## Building forms from other data sources

At the moment, we've written [a job](https://github.com/LBHackney-IT/social-care-recording/blob/main/jobs/transform-forms.js) that converts a CSV into the correct form format.

The goal is to make it possible for non-developers to edit forms with a headless CMS like Contentful or WordPress. We would use the API of one of these tools to recieve source JSON describing the possible forms and convert it to the needed format.

We've also written a script [convert Google Forms](https://github.com/LBHackney-IT/lbh-social-care-frontend/wiki/Converting-a-Google-Form) in one step.

## Storing answers

Answers are stored as a block of JSON that corresponds to the form's own structure. It's an array of objects, one per step, where the keys are the unique `id` of the question, and the value is the answer.

The app is agnostic about what happens to answers after a submission is finished.

## How forms are rendered

The two most interesting components are `<StepForm/>` and `<FlexibleFields/>`.

`<StepForm/>` takes the fields for the step it represents and loops through them, rendering `<FlexibleFields/>` once for each. It also calculates the correct initial values, checking whether there is any existing data, either from an unfinished submission or an initial prefill.

It also generates a [Yup](https://github.com/jquense/yup) validation schema, taking custom error messages and whether fields are required into account.

`<FlexibleFields/>` then checks the `type` value of the field and renders the correct field component to match.

**IMPORTANT:** Because formik uses dot notation to understand where forms should be nested, it's not a good idea to use dots in your field IDs.