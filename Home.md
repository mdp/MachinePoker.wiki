# Machine Poker Guide

## Building your bot

Bots are written in CommonJS, and simple need to export a 'play' function

Example: At it's simplest, a bot should return a bet. Bets are essentially what's
getting added to the pot. You can think about it as throwing new chips into the pot.

```javascript
exports.play = function(game) {
  if(game.state !== "complete") {
    if(game.betting.minToCall){
      return game.betting.minToCall - game.me.wagered;
    } else { return 0 }
  }
};
```
### Game data

Looking at the function call, you should expect to be passed an argument
consisting of the game data. This data contains information about the game's
state, players and their actions, your own state(including your cards), and
your betting options.

```javascript
{ community: [ 'Kh', '7c', '2c' ],
  state: 'flop',
  round: 1,
  betting: { minToCall: 10, minToRaise: 20, canRaise: true },
  me: 
   { name: 'Me',
     blind: 5,
     ante: 0,
     wagered: 10,
     state: 'active',
     chips: 990,
     actions: { 'pre-flop': [ { type: 'call', bet: 5 } ] },
     cards: [ '6s', 'Qh' ],
     position: 0,
     brain: {} },
  players: 
   [ { name: 'Me',
       blind: 5,
       ante: 0,
       wagered: 10,
       state: 'active',
       chips: 990,
       actions: { 'pre-flop': [ { type: 'call', bet: 5 } ] } },
     { name: 'CallBot #1',
       blind: 10,
       ante: 0,
       wagered: 10,
       state: 'active',
       chips: 990,
       actions: { 'pre-flop': [ { type: 'check' } ] } },
     { name: 'RandBot #1',
       blind: 0,
       ante: 0,
       wagered: 10,
       state: 'active',
       chips: 990,
       actions: { 'pre-flop': [ { type: 'call', bet: 10 } ] } } ] }
```


### Betting

A bet of 0 will result in a fold or check depending on the game situation. A bet of
less than 0 will force a fold.



### Basic format

### Your brain

## Game data

### During gameplay

### Settled game data

