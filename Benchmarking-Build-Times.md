# Current Build Times

I've performed 5 tests for each site and documented them [in this spreadsheet](https://docs.google.com/spreadsheets/d/1HNw356KR3nfJSqnMHYESnq0cgZaN9p72NBgGe9fznWY/edit?usp=sharing). For each one I ran `gatsby clean && gatsby develop` and averaged the times:

## Docs Site 
### gatsby develop
#### Gatsby v3.3.1
* **Total Build Time** - `413.75s`
* Long Processes
  * **source and transform nodes** - `312.03`
  * **Building development bundle** - `62.65`
  * **createPages** - `27.53`

#### Gatsby v3.5.1 (Ruairi's Laptop :()
* **Total Build Time** - `806.68s`
* Long Processes
  * **source and transform nodes** - `598.32`
  * **Building development bundle** - `125.97`
  * **createPages** - `27.53`

### yarn build:production
#### Gatsby v3.3.1
* **Total Build Time** - `3,695.44s`
* Long Processes
  * **run page queries** - `2,605.72s - 8248/8248 3.01/s`
  * **source and transform nodes** - `533.06s`
  * **Building static HTML for pages** - `231.41s`
  * **Building production JavaScript and CSS bundles** - `121.99s`
  * **onPostBuild** - `66.93s`
  * **Building HTML renderer** - `36.47s`
  * **createPages** - `34.21s`
  * **createPagesStatefully** - `18.23s`

#### Gatsby v3.5.1 (Ruairi's Laptop :()
* **Total Build Time** - `3,970.73s`
* Long Processes
  * **run page queries** - `2,886.14s - 8330/8330 3.00/s`
  * **source and transform nodes** - `522.80s`
  * **Building static HTML for pages** - `230.86s`
  * **Building production JavaScript and CSS bundles** - `126.54s`
  * **onPostBuild** - `70.40s`
  * **Building HTML renderer** - `43.16s`
  * **createPages** - `38.67s`
  * **createPagesStatefully** - `7.98s`

# Gatsby Feature Flags

We currently have the following enabled on all sites:

* DEV_SSR
* PRESERVE_WEBPACK_CACHE
* PRESERVE_FILE_DOWNLOAD_CACHE

Other FF's that may help:
* PARALLEL_SOURCING
  * **Note:** The site failed to build when I tried this, maybe something to do with the order our plugins execute?
* GATSBY_EXPERIMENTAL_QUERY_CONCURRENCY
* GATSBY_CPU_COUNT

# Other Options

Writing code to only choose a subset of pages when developing
 - https://www.gatsbyjs.com/docs/how-to/performance/improving-build-performance/#improving-develop-times

## New Relic Trace API

This is another option for visualising traces, though would take some work to implement as it's not easy to export data directly from Jaeger and needs reformatting to send to NR. NR accepts `Zipkin` formatted traces but I couldn't get this working right away so would need further exploration.

**Update:** There is an Early Access for Open Telemetry Native Support that would allow us to use Jaeger format, i've asked about getting added as this would be the ideal solution
 - https://docs.newrelic.com/whats-new/2021/04/native-support-opentelemetry/

# Tracing with Gatsby
## Jaeger
Gatsby gives the option of adding Tracing to the `develop` and `build` commands, so i've setup an example using [Jaeger and Docker](https://www.gatsbyjs.com/docs/performance-tracing/#local-jaeger-with-docker) with the following setup:

https://github.com/newrelic/docs-website/tree/ruairi/buildtime-tracing

1. Run `yarn add jaeger-client`

2. Make sure Docker Daemon is on then run:
```
docker run -d --name jaeger \
    -e COLLECTOR_ZIPKIN_HTTP_PORT=9411 \
    -p 5775:5775/udp \
    -p 6831:6831/udp \
    -p 6832:6832/udp \
    -p 5778:5778 \
    -p 16686:16686 \
    -p 14268:14268 \
    -p 9411:9411 \
    jaegertracing/all-in-one:1.8
```

3. Then run either of these commands depending on what you're tracing:
```
gatsby develop --open-tracing-config-file node_modules/gatsby/dist/utils/tracer/jaeger-local.js
gatsby build --open-tracing-config-file node_modules/gatsby/dist/utils/tracer/jaeger-local.js
```

Once it's done you should be able to query the traces at `http://localhost:16686/search`.

I've also added tags in the `/node_modules/gatsby/dist/utils/tracer/jaeger-local.js` file to be able to differentiate between different commands and different flags/features

```
const options = {
    tags: {
      'command': 'develop',
      'flag': 'DEV_SSR'
    }
  }
```

Here's the initial run for `gatsby develop` on the Docs site as an example:
![Screenshot 12-05-2021 14-18-20](https://user-images.githubusercontent.com/17122543/117981500-fa0cae00-b32c-11eb-84fd-e9bfbf3c5726.png)


