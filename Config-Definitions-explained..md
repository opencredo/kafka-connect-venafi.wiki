``venafi.base.url``
  Url to TPP api with /VEDSDK

  * Type: string
  * Valid Values: non-empty string and no ISO control characters
  * Importance: high

``venafi.password``
  The password to use with the /VEDSDK api.

  * Type: string
  * Importance: high

``venafi.username``
  The username to use with the /VEDSDK api.

  * Type: string
  * Importance: high

``venafi.topic``
  TOPIC to publish TPP log data to.

  * Type: string
  * Default: TPP-LOGS
  * Valid Values: non-empty string and no ISO control characters
  * Importance: high

``venafi.batch.size``
  Window of data to pull from log api.

  * Type: int
  * Default: 100
  * Valid Values: [2,...,10000]
  * Importance: low

``venafi.poll.interval``
  Poll interval in milliseconds.

  * Type: int
  * Default: 1000
  * Importance: low

