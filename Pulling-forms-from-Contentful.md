We can ingest flexible forms from [Contentful](https://contentful.com).

This is good because:
- Non-developers can use Contentful
- Designers can more rapidly iterate on forms without having to wait for developers
- Contentful makes it easy to re-use fields, steps or entire themes across forms, minimising duplication

## How?

First, generate an access token for the [content delivery API](https://www.contentful.com/developers/docs/references/content-delivery-api/#/introduction/authentication), and add the following to your `.env` file:

```
CONTENTFUL_SPACE_ID
CONTENTFUL_ACCESS_TOKEN
```
Then, run `npm run contentful:import` to pull in every form defined on Contentful.

A new file, `data/flexibleForms/contentfulForms.ts` will be generated, which you can then save, commit and use immediately.

## Known issues

It's important to **publish** all the themes, steps and fields in a form before trying to ingest it. If a form references draft entries, it will not be correctly imported.

