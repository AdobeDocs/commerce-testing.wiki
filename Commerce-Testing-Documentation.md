Welcome to the commerce-testing wiki!

This wiki provides detailed work instructions for maintaining the [Commerce Testing](https://developer.adobe.com/commerce/testing/) technical documentation site.

The `commerce-testing` repo contains source files (primarily Markdown) for the [Application Testing](https://developer.adobe.com/commerce/testing/guide/) and [Functional Acceptance Testing](https://devdocs.magento.com/mftf/docs/introduction.html) guides.

# Project structure

As a maintainer, your primary task will involve editing content in the `.md` files. However, you may also need to edit `.js` files to update the site navigation. Both `.md` and `.js` files are stored in the `src/` directory. See the following for a description of the structure of the `src/` directory:

- `src/data/`: Contains `.js` files that control site navigation.
- `src/pages/`: Contains `.md` files that include documentation (also includes images, such as `.png` and `.svg`).

# Common maintenance tasks

The `commerce-testing` repo is a [Gatsby](https://www.gatsbyjs.com/) project that uses the [`aio-theme`](https://github.com/adobe/aio-theme) for core functionality (e.g., styling, Gatsby plugins). The `aio-theme` README provides advanced instructions for customizing a project, but it contains a lot of extra information that isn't necessary for the most common documentation tasks, including:

- Editing an existing page
- Adding a new page
- Deploying the site to the staging environment
- Deploying the site to the production environment
- Indexing new or updated content for site search

## Edit a page

## Add a new page

## Deploy the site

### Staging

### Production

## Index the site for search






