We can ingest [flexible forms](https://github.com/LBHackney-IT/lbh-social-care-frontend/wiki/How-to-create-and-modify-forms) from [Contentful](https://contentful.com).

This is good because:
- Non-developers can use Contentful
- Designers can more rapidly iterate on forms without having to wait for developers
- Contentful makes it easy to re-use fields, steps or entire themes across forms, minimising duplication

## Why Contentful?

It's agnostic about how data is consumed, has a friendly API and a generous free tier.

It is possible to export the content models defined in a Contentful account if we want to change accounts in the future.

## Ingesting forms

We have a Contentful account configured to roughly match the data schema of our forms.

First, generate an access token for the [content delivery API](https://www.contentful.com/developers/docs/references/content-delivery-api/#/introduction/authentication), and add the following to your `.env` file:

```
CONTENTFUL_SPACE_ID
CONTENTFUL_ACCESS_TOKEN
```
Then, run `npm run contentful:import` to pull in every form defined on Contentful.

The file `data/flexibleForms/contentfulForms.ts` will be regenerated, which you can then save, commit and use immediately.

## Known issues

It's important to **publish** all the themes, steps and fields in a form before trying to ingest it. If a form references draft entries, it will not be correctly imported.

Some advanced form settings, like canonical URLs or complex defaults (like calculating the current date) cannot be specified using Contentful's interface. In these situations it's probably best to pull the form in as a one-off and then make hardcoded changes.
