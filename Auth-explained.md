## Auth

For game server developers, this server has an public client id and a private client secret. This is what the
`GET` `/auth/developer` route will display. The developer will store these somewhere save and hit `POST`
`/auth/developer` to get a token to use on the api. The token needs to be renewed when it expires (currently
it expires after [24 hours](https://github.com/andykais/warner-bros-games-api/blob/dev/src/config.js#L14)).
A token will give a developer access to that game title, but bar access to the rest of the game titles. This
prevents developers from meddling with other game title matches, or viewing users in other game titles.
There is a screen recording that shows how this is accomplished in
[./example-queries/screen-record-developer-flow.mp4](./example-queries/screen-record-developer-flow.mp4).

```graphql
# game server developer is limited to
{
  gameTitle {
    smashBros {
      ...
    }
  }
}
```

For traditional users (most likely users of the 'steam-like' client), auth is handled in the traditional
`POST` `/auth/user` `{"email": "user", "password":"pass"}`. Users have access to data surrounding their
user but not the ability to start matches or set stats & achievements.
There is a screen recording that shows how this is accomplished in
[./example-queries/screen-record-user-flow.mp4](./example-queries/screen-record-user-flow.mp4).

```graphql
# traditional user is limited to
{
  user {
    ...
  }
}
```

##### Incomplete parts of developer auth

- developers should be saved as users with developer access in the database.
- `GET` `/auth/developer` should only show game titles that a developer user owns, not all titles.
- client ids and secrets should only be accessible once, any subsequent request to view them should 'rotate' the secret. 

##### Incomplete parts of user auth

- passwords are stored in plaintext in the database
- auth endpoints do not have any checks in place for brute force attacks

