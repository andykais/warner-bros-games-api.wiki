This is where I explain why I used certain technologies.

## GraphQL

I chose GraphQL over traditional REST endpoints because of the re-usability I can take advantage of, and
because in this project models & types are generated when the server starts. GraphQL, besides being well
structured, also gives a schema developers can poke around in, which is a huge win for a developer new to a
project trying to understand how to get, update & delete values.

## MongoDB
I chose MongoDB because I believed it would lend itself well to GraphQL, since GraphQL is all about resolving structured objects, and mongo stores structured documents. This was mostly true, though some of the relationships between matches, users, and different games would be more outright clear in a RDM database.