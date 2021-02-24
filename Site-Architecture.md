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
Content coming soon.

## 🖥 Local development
Content coming soon. (Don't forget about conventional commits)

## 🗂 Directory structure
Content coming soon.

## 🤖 Github actions
Content coming soon.