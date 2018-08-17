One of the advantages of Necromancer is that you can play with different custom decks. With a couple of clicks you can be playing with cards created by yourself or by community. Totally customizable.

See below **How to create a custom deck** for creating your own.

See below **How to install a custom deck** for installing it once you have a custom image.

### How to create a custom deck
To create a custom deck just create a folder with this structure:
```
Custom Deck
│   fireCards.json
│   waterCards.json    
│   airCards.json
│   earthCards.json
│   airCards.json
│   enemyCards.json
└───img
│   │   monster.png
│   │   wizard.png
```

As you can see, there are 6 **JSON** files and a **img** folder. Each **JSON** should contain this syntax indicating the card values and referencing the image file name.
```json
[{
    "id": "firewall",
    "type": "card",
    "ElementalType": "fire",
    "image": "firewall.png",
    "life": 5,
    "attack": 0,
    "cost": 2
}, {
    "id": "priest",
    "type": "card",
    "ElementalType": "fire",
    "image": "priest.png",
    "life": 13,
    "attack": 3,
    "cost": 3
}, ... ]

```
Finally, you must include all referenced card images inside **img** folder. Now you have your own custom deck.

### How to install a custom deck
Once you have a custom deck folder put it inside **src/decks/** and select it from the game Options window. [See the following video about how to install](https://www.youtube.com/watch?v=SBXIMQAQU5A). Then you should be avaible to play

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/SBXIMQAQU5A/0.jpg)](https://www.youtube.com/watch?v=SBXIMQAQU5A)
