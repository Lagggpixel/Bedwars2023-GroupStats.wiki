Welcome to Bedwars2023 GroupStats plugin wiki.


About REST API usage

Main Link: <your_ip_address>:<port>/stats

Parameters:
`uuid` - The uuid of the player to search
`name` - The name of the player to search (not recommended)

If both `uuid` and `name` is passed into the API, the `uuid` will be used.

Response errors:
`410` - The `uuid` passed is not a valid uuid
`411` - No `name` or `uuid` is passed in
`400` - Data about the player was not found