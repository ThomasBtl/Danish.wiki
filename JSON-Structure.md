### Card Object
```JSONC
    {
        "uid": 123,
        "color": "diamond",
        "number": 13
    }
```

### Game State
```JSONC
    {
        "gameID": 123456789,
        "playerID": 123456789,
        "turnNumber": 25,
        "gameState": 3, // 0 : setup, 1  ongoing, 2 : duel, 3 : finished
        "playersState": {
            "123456788": {
                "state": 0, // 0 : waiting, 1 : playing
                "nbCardsInHand": 789456, // very unlucky player
                "nbCardsBackFaced": 3,
                "frontFacingCards": [
                    {/*CardObject*/}
                ]
            },
        },
        "ownState": {
            "state": 0, // 0 : waiting, 1 : playing
            "cardsInHand": [
                {/*CardObject*/}
            ],
            "nbCardsBackFaced": 3,
            "frontFacingCards": [
                {/*CardObject*/}
            ]
        },
        "nextPlayerID": 474234,
        "shitPile": {
            "totalAmount": 123456,
            "last4Cards": [
                {/*CardObject*/}
            ]
        },
        "topCard": {/*CardObject*/},
        "amountOfCardsLeft": 123456,
    }
```

### Action
```JSONC
    {
        "gameID": 123456789,
        "playerID": 123456789,
        "actionType": 3, // 0 : play a card, 1 : take shit pile, 3 : attack
        "cardID": 123456789, // optional
        "attackedPlayerID": 123456789,
    }
```
