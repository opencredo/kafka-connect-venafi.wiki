``venafi.base.url``
  Url to TPP api with /VEDSDK

  * Type: string
  * Default: https://localhost:443/vedsdk
  * Importance: high

``venafi.password``
  The password to use with the /VEDSDK api.

  * Type: string
  * Default: placeholder_password
  * Importance: high

``venafi.topic``
  TOPIC to publish TPP log data to.

  * Type: string
  * Default: TPP-LOGS
  * Importance: high

``venafi.username``
  The username to use with the /VEDSDK api.

  * Type: string
  * Default: placeholder_username
  * Importance: high

``venafi.batch.size``
  Window of data to pull from log api.

  * Type: int
  * Default: 100
  * Importance: low

``venafi.poll.interval``
  Poll interval in milliseconds.

  * Type: int
  * Default: 1000
  * Importance: low