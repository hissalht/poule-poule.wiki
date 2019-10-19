# Lobbies

A lobby is a group of players.

- An User can create a lobby. They becomes the "leader" of that lobby.
- The lobby leader decides when to start the game.
- Each lobby is associated with a unique URL which can be used to join the lobby.
- Once the game has started, it is no longer possible to join the lobby.
- If the lobby leader leaves, the new lobby leader is the player who joined first. If the last player leaves, the lobby is closed.
- When the game ends, the lobby is closed.

# Socket.io events

## Server > Client

Event | Payload | Description
----- | ------- | -----------
`pp:card` | `{string}` Card type. | Sent at a regular interval for each card revealed.
`pp:winner` | `{string}` Player id. | Sent when a player won the round.
`pp:loser` | `{string}` Player id. | Sent when a player "lost" the round, i.e. when they "hit" but there are less than 5 eggs in the stack
`pp:joined` | `{string}` Player id. | Sent when a player joins the lobby.
`pp:left` | `{string} Player id. | Sent when a player leaves the lobby.

## Client > Server

Event | Payload | Description
----- | ------- | -----------
`pp:hit` | `NA` | Sent by a player who thinks there are 5 eggs in the stack