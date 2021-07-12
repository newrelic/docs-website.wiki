Translation jobs are determined by several workflows:

 - [get-slugs-to-translate](https://github.com/newrelic/docs-website/blob/develop/.github/workflows/get-slugs-to-translate.yml)
 - [send-content-to-translate](https://github.com/newrelic/docs-website/blob/develop/.github/workflows/send-content-to-translate.yml)
 - [check-translations-and-deserialize](https://github.com/newrelic/docs-website/blob/develop/.github/workflows/check-translations-and-deserialize.yml)

## get-slugs-to-translate

This workflow runs the [add-files-to-translation-queue](https://github.com/newrelic/docs-website/blob/develop/scripts/actions/add-files-to-translation-queue.js) script. 

### loadFromDB

Loads data from DynamoDB TranslationQueue table. Looks for file paths that have been put in the `to_translate` queue, example data:
```json
{
  "locales": {
    "jp": [
      "src/content/docs/infrastructure/install-infrastructure-agent/linux-installation/install-infrastructure-monitoring-agent-linux.mdx",
    ]
  },
  "type": "to_translate"
}
```