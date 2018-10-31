These are the assumptions I have made when building the api. They detail where behavior is limited, and what I expect the audience of the api to look like.

- Users are created on the main "steam" site, therefore a single game does not have authority to modify or
  create users, only stats & achievements.
- A game dev team should only modify stats & achievements about their own game.
- there is a real time game server setting stats & achievements, it therefore is where a calculates stats &
  awards achievements
  - as a secondary note, it is possible that a local game not connected to a server can still set stats &
    achievements if it has the proper client id & secret
- a user cannot be logged into more than 1 machine at a time
- achievements cannot be taken away, and are booleans
- stats are scalar values (count, time, string)
- users are the only ones who modify their personal information (if a developer needs to, then they need the
  user's username and password)
