How does this thing work?

## Table of Contents
* [Stack](#-stack)
  * [JAMstack](#-jamstack)
  * [Tools](#tools)
  * [Gatsby plugins](#-gatsby-plugins)
  * [Gatsby theme](#-gatsby-theme)
  * [Hosting and deployment](#-hosting-and-deployment)
* [Local development](#-local-development)
* [Directory structure](#-directory-structure)
* [Github actions](#-github-actions)

## 🥞 Stack
At a high level, [docs.newrelic.com](https://docs.newrelic.com) is built with [React](https://reactjs.org/) and [MDX](https://mdxjs.com/). It uses [Gatsby](https://www.gatsbyjs.com/) as a static site generator and is hosted on [AWS Amplify](https://aws.amazon.com/amplify/).

### 🎸 JAMstack
[JAM](https://jamstack.wtf/#what-is-jamstack) stands for Javascript, APIs & Markup. A core part of the site architecture is [Gatsby](https://www.gatsbyjs.com/) which is uses as a static-site generator. Pages are built by combining Markup (MDX) and Javascript (React) and hosted as static HTML files.

> There is _no_ back-end or CMS powering the site.

### 🛠 Tools
| Tool | Description |
| - | - |
| [Gatsby](https://www.gatsbyjs.com/) | Static site generator |
| [`newrelic/gatsby-theme-newrelic`](https://github.com/newrelic/gatsby-theme-newrelic/) | Shared New Relic components and site configuration (see below) |
| [MDX](https://mdxjs.com/) | Markdown + React components for authoring content |
| [React](https://reactjs.org/) | Custom components & view layer |
| [GraphQL](https://graphql.org/) | Querying content within the site |
| [Emotion](/docs/introduction) | CSS in JS (styles) |
| [Github Actions](https://github.com/features/actions) | Task automation ([see below](#-github-actions)) |
| [AWS Amplify](https://aws.amazon.com/amplify/) | Hosting & deployments ([see below](#-hosting-and-deployment)) |
| [Yarn](https://yarnpkg.com/) | Package management & task runner |

### 🔌 Gatsby plugins
In addition to the technologies listed above, we use a number of [Gatsby plugins](https://www.gatsbyjs.com/plugins). In addition to established third-party plugins, we've also created a few [custom plugins](https://github.com/newrelic/docs-website/tree/develop/plugins) to handle specific tasks. For a complete list of plugins, check out our [`package.json`](https://github.com/newrelic/docs-website/blob/develop/package.json) file.

### 🎨 Gatsby theme
[`newrelic/gatsby-theme-newrelic`](https://github.com/newrelic/gatsby-theme-newrelic/)

New Relic has developed a [Gatsby theme](https://www.gatsbyjs.com/docs/themes/) which includes components and configuration shared across several website. The [Open Source](https://opensource.newrelic.com/) and [Developer](https://developer.newrelic.com/) site both make use of this theme. For more information on how to use the components and configuration, refer to the [`README`](https://github.com/newrelic/gatsby-theme-newrelic/tree/develop/packages/gatsby-theme-newrelic).

### 🌐 Hosting and deployment
The site is currently hosted on [AWS Amplify](https://aws.amazon.com/amplify/) (and is connected to the repository via a webhook). To deploy a new version of the site, simply merge into `main` (our mainline branch). Amplify will:

1. Build the site by running `yarn build:production`.
2. If the build succeeds, deploy the new version.
3. If the build fails, do keep the previous version deployed.

Additionally, whenever a pull request is created, a "preview" environment will be spun up. A link for this environment can be found in the "checks" tab for the pull request.

For more information about our CD settings, check out the [`amplify.yml`](https://github.com/newrelic/docs-website/blob/develop/amplify.yml) file. For information about other CI processes, see [Github actions](#-github-actions) below.

## 🖥 Local development
To run the project locally, you will need the following dependencies:
* Node 12.x
* Yarn

To get the project running locally, follow these steps:
1. Clone the repository.
2. Install the dependencies by running `yarn`.
3. Start the development server by running `yarn start`.

The first time you start the server on a machine, it will take a while to run. Subsequent runs should be faster (Gatsby caching).

For more information, see [`CONTRIBUTING.md`](https://github.com/newrelic/docs-website/blob/develop/CONTRIBUTING.md).

## 🗂 Directory structure
Here is a list of the commonly-used directories (see below for a description of each):
```
.github/workflows/
codemods/
gatsby/
plugins/
rehype-plugins/
scripts/actions/
src/
  | @newrelic/gatsby-theme-newrelic/
  | announcements/
  | components/
  | content/
      | docs/
      | whats-new/
  | data-dictionary/events/
  | data/
  | hooks/
  | i18n/
      | content/
      | nav/
      | translations/
  | layouts/
  | manual-edits/
  | nav/
  | pages/
  | templates/
  | utils/
```

| Path | Description |
| - | - |
| [`.github/workflows/`](https://github.com/newrelic/docs-website/tree/develop/.github/workflows) | Configuration for our Github actions ([see below](#-github-actions)) |
| [`codemods/`](https://github.com/newrelic/docs-website/tree/develop/codemods) | Files & utilities used when migrating from the previous site |
| [`gatsby/`](https://github.com/newrelic/docs-website/tree/develop/gatsby) | Gatsby lifecycle functions |
| [`plugins/`](https://github.com/newrelic/docs-website/tree/develop/plugins) | Custom Gatsby plugins |
| [`rehype-plugins/`](https://github.com/newrelic/docs-website/tree/develop/rehype-plugins) | Plugins used by [rehype](https://github.com/rehypejs/rehype) (HTML AST parser) |
| [`scripts/actions/`](https://github.com/newrelic/docs-website/tree/develop/scripts/actions) | Node scripts used by Github actions |
| [`src/@newrelic/gatsby-theme-newrelic/`](https://github.com/newrelic/docs-website/tree/develop/src/%40newrelic/gatsby-theme-newrelic) | [Shadowing](https://www.gatsbyjs.com/docs/how-to/plugins-and-themes/shadowing/) (replacing) parts of our theme |
| [`src/announcements/`](https://github.com/newrelic/docs-website/tree/develop/src/announcements) | MDX files that power our [Announcement Banner](https://github.com/newrelic/gatsby-theme-newrelic/tree/develop/packages/gatsby-theme-newrelic#announcements) |
| [`src/components/`](https://github.com/newrelic/docs-website/tree/develop/src/components/) | Docs site-specific React components |
| [`src/content/docs/`](https://github.com/newrelic/docs-website/tree/develop/src/content/docs) | Main site content (MDX) |
| [`src/content/whats-new/`](https://github.com/newrelic/docs-website/tree/develop/src/content/whats-new) | Whats new posts (grouped by date) |
| [`src/data-dictionary/events/`](https://github.com/newrelic/docs-website/tree/develop/src/data-dictionary/events) | Content that powers the [Attribute Dictionary](https://docs.newrelic.com/attribute-dictionary) |
| [`src/data/`](https://github.com/newrelic/docs-website/tree/develop/src/data) | Misc. site configuration and state management |
| [`src/i18n/content/`](https://github.com/newrelic/docs-website/tree/develop/src/i18n/content) | Site content in languages other than English |
| [`src/i18n/nav/`](https://github.com/newrelic/docs-website/tree/develop/src/i18n/nav) | JSON files for navigation in other languages |
| [`src/i18n/translations`](https://github.com/newrelic/docs-website/tree/develop/src/i18n/translations) | JSON files for individual translation strings |
| [`src/layouts/`](https://github.com/newrelic/docs-website/tree/develop/src/layouts) | React components that control the overall site layout |
| [`src/manual-edits/`](https://github.com/newrelic/docs-website/tree/develop/src/manual-edits) | Content that was adjusted manually during pre-migration development |
| [`src/nav/`](https://github.com/newrelic/docs-website/tree/develop/src/nav) | YAML files for configuring the site navigation |
| [`src/pages/`](https://github.com/newrelic/docs-website/tree/develop/src/pages) | Unique top-level pages (e.g. the [404](https://docs.newrelic.com/404) page) |
| [`src/templates/`](https://github.com/newrelic/docs-website/tree/develop/src/templates) | React components that control page-specific layout |
| [`src/utils/`](https://github.com/newrelic/docs-website/tree/develop/src/utils) | Constants and common helper utilities |

## 🤖 Github actions
Content coming soon.