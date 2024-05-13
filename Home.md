# Welcome
Welcome to Bedwars2023 GroupStats plugin wiki.


# About REST API usage

Main Link: `<your_ip_address>:<your_port>/stats` <br>
<br>
Parameters: <br>
`uuid` - The uuid of the player to search <br>
`name` - The name of the player to search (not recommended) <br>
<br>
If both `uuid` and `name` is passed into the API, the `uuid` will be used. <br>
<br>
Response errors: <br>
`410` - The `uuid` passed is not a valid uuid <br>
`411` - No `name` or `uuid` is passed in <br>
`400` - Data about the player was not found <br>