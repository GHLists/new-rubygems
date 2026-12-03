# New RubyGems

Hourly lists of gems newly published to
[RubyGems](https://rubygems.org/), taken from the
[latest activity API](https://rubygems.org/gems/rubygems-api-key).
A GitHub Actions workflow runs every hour, fetches the gems created since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-gems-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-03 09:21 UTC

New gems created between 2026-12-03 08:19 UTC and 2026-12-03 09:21 UTC.

[Full CSV](data/new-gems-2026-12-03T09-21-49-078559Z.csv)

| Created (UTC) | Gem | Version | Author | Licenses | Description |
| :------------ | :-- | :------ | :----- | :------- | :---------- |
| 2026-12-03 08:45:09 | [deployagram-logger-client](https://rubygems.org/gems/deployagram-logger-client) | 0.1.0 | Deployagram | SEE LICENSE IN LICENSE | Writes interactions, sequence-diagram markers, test-run ends and Kafka records… |
| 2026-12-03 08:45:44 | [deployagram-core](https://rubygems.org/gems/deployagram-core) | 0.1.0 | Deployagram | SEE LICENSE IN LICENSE | The HTTP Proxy configuration, and the recorder for a test's own HTTP call to th… |
| 2026-12-03 08:45:50 | [deployagram-environment](https://rubygems.org/gems/deployagram-environment) | 0.1.0 | Deployagram | SEE LICENSE IN LICENSE | A URL in DEPLOYAGRAM_LOGGER_URL or DEPLOYAGRAM_PROXY_URL is used first, then a… |
| 2026-12-03 08:45:55 | [deployagram-kafka](https://rubygems.org/gems/deployagram-kafka) | 0.1.0 | Deployagram | SEE LICENSE IN LICENSE | Records consumed and produced Kafka records to the Collector, and starts a KRaf… |
| 2026-12-03 08:46:05 | [deployagram-karafka](https://rubygems.org/gems/deployagram-karafka) | 0.1.0 | Deployagram | SEE LICENSE IN LICENSE | Subscribes to Karafka's consumer.consume event, which fires before the consumer… |
| 2026-12-03 08:46:12 | [deployagram-phobos](https://rubygems.org/gems/deployagram-phobos) | 0.1.0 | Deployagram | SEE LICENSE IN LICENSE | A Phobos handler recorder: it reports each consumed record in around_consume, b… |
| 2026-12-03 08:46:19 | [deployagram-racecar](https://rubygems.org/gems/deployagram-racecar) | 0.1.0 | Deployagram | SEE LICENSE IN LICENSE | A Racecar instrumenter that reports each consumed record before the consumer pr… |
| 2026-12-03 08:46:21 | [deployagram-webmock](https://rubygems.org/gems/deployagram-webmock) | 0.1.0 | Deployagram | SEE LICENSE IN LICENSE | The WebMock equivalent of the Node MSW and Nock recorders. Requires the webmock… |
| 2026-12-03 08:46:25 | [deployagram-vcr](https://rubygems.org/gems/deployagram-vcr) | 0.1.0 | Deployagram | SEE LICENSE IN LICENSE | Records the outbound HTTP calls of a test that uses VCR, both those sent to the… |
| 2026-12-03 08:46:27 | [deployagram-rspec](https://rubygems.org/gems/deployagram-rspec) | 0.1.0 | Deployagram | SEE LICENSE IN LICENSE | Starts the Collector and Proxy once per run, posts the Proxy configuration befo… |
| 2026-12-03 08:46:35 | [deployagram-minitest](https://rubygems.org/gems/deployagram-minitest) | 0.1.0 | Deployagram | SEE LICENSE IN LICENSE | Starts the Collector and Proxy once per run, posts the Proxy configuration befo… |
| 2026-12-03 08:46:39 | [deployagram-cucumber](https://rubygems.org/gems/deployagram-cucumber) | 0.1.0 | Deployagram | SEE LICENSE IN LICENSE | Starts the Deployagram Collector and HTTP Proxy once per run, posts the Proxy c… |

## Data source

Data comes from the [RubyGems.org API](https://rubygems.org/api), operated by
RubyGems.org. Gem metadata is provided by the gem authors and is available
under the license stated on each gem's page. RubyGems.org is a trademark of
RubyGems.org LLC; this project is not affiliated with or endorsed by them.
