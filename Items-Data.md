All Data here can be found inside `gm_GlobalScript_scrItems` Script on UndertaleModTool

**Last Updated for: v1.5.2**

_____________
# createItem function
`createItem(number, name, description, objectId, weaponType, witchDescription, mommyDescription, unknown1, unknown2, price)`
1. **number:** Internal ID the game uses for the items list, it must be written with a bitshift operator, as for example: `(3 << 0)` would be item 3.
2. **name:** Self explanatory
3. **description:** Description shown when the item is on the ground and you get close/hover your mouse over
4. **witchDescription:** Description from Cordelia's Shop
5. **mommyDescription:** Description from Roselia's Shop (playing as Cordelia), copies `witchDescription` if you set it to an empty string: ""
6. **unknown1:** Unknown Character Description from a Shop, presumably Faith, based on the happy/cute tone on the dialogue, copies `witchDescription` if you set it to an empty string: ""
7. **unknown2:** Unknown Character Description from a Shop, presumably the Cultist, based on the grumpy/indifferent tone on the dialogue, copies `witchDescription` if you set it to an empty string: ""
8. **price:** Shop price, use `100` for "Low", `200` for "Mid", `300` for "High" and `500` for "Insane", other values don't get properly tagged, so it's recommended that you use only the numbers listed. Using `10000` or anything higher will prevent the item from being sellable.

_____________
# Items List
### Lighter
* **Internal ID:** (0 << 0)
* **Texture ID:** 0
* **Price:** 200

### Eyedrops
* **Internal ID:** (1 << 0)
* **Texture ID:** 1
* **Price:** 100

### Taser
* **Internal ID:** (2 << 0)
* **Texture ID:** 2
* **Price:** 200

### Vampire Charm
* **Internal ID:** (3 << 0)
* **Texture ID:** 3
* **Price:** 300

### Smashed Pumpkin
* **Internal ID:** (4 << 0)
* **Texture ID:** 4
* **Price:** 500

### Stomping Boots
* **Internal ID:** (5 << 0)
* **Texture ID:** 5
* **Price:** 200

### Fear Itself
* **Internal ID:** (6 << 0)
* **Texture ID:** 6
* **Price:** 300

### Red Candle
* **Internal ID:** (7 << 0)
* **Texture ID:** 7
* **Price:** 100

### Garlic Necklace
* **Internal ID:** (8 << 0)
* **Texture ID:** 8
* **Price:** 100

### Candy Bag
* **Internal ID:** (9 << 0)
* **Texture ID:** 9
* **Price:** 300

### Map
* **Internal ID:** (10 << 0)
* **Texture ID:** 10
* **Price:** 200

### Choco Bar
* **Internal ID:** (11 << 0)
* **Texture ID:** 11
* **Price:** 200

### Block of Ice
* **Internal ID:** (12 << 0)
* **Texture ID:** 12
* **Price:** 200

### Bonker
* **Internal ID:** (13 << 0)
* **Texture ID:** 13
* **Price:** 100

### Gold Herb
* **Internal ID:** (14 << 0)
* **Texture ID:** 14
* **Price:** 300

### Evil's Bane
* **Internal ID:** (15 << 0)
* **Texture ID:** 15
* **Price:** 500

### Blood Vial
* **Internal ID:** (16 << 0)
* **Texture ID:** 16
* **Price:** 100

### Strange Fruit
* **Internal ID:** (17 << 0)
* **Texture ID:** 17
* **Price:** 300

### Cursed Crown
* **Internal ID:** (18 << 0)
* **Texture ID:** 18
* **Price:** 500

### Spirit Jar
* **Internal ID:** (19 << 0)
* **Texture ID:** 19
* **Price:** 500

### Duane Burger
* **Internal ID:** (20 << 0)
* **Texture ID:** 20
* **Price:** 200

### Super Shells
* **Internal ID:** (21 << 0)
* **Texture ID:** 21
* **Price:** 200

### Special Rounds
* **Internal ID:** (22 << 0)
* **Texture ID:** 22
* **Price:** 200

### Gunpowder
* **Internal ID:** (23 << 0)
* **Texture ID:** 23
* **Price:** 100

### Spiked Bracelet
* **Internal ID:** (24 << 0)
* **Texture ID:** 24
* **Price:** 300

### Demon Lung
* **Internal ID:** (25 << 0)
* **Texture ID:** 25
* **Price:** 300

### Silver Pendant
* **Internal ID:** (26 << 0)
* **Texture ID:** 26
* **Price:** 200

### Polisher
* **Internal ID:** (27 << 0)
* **Texture ID:** 27
* **Price:** 100

### Tankmen Doll
* **Internal ID:** (28 << 0)
* **Texture ID:** 28
* **Price:** 500

### Liquid Luck
* **Internal ID:** (29 << 0)
* **Texture ID:** 29
* **Price:** 500

### Ball 'n' Chain
* **Internal ID:** (30 << 0)
* **Texture ID:** 30
* **Price:** 100

### Dynamite Stick
* **Internal ID:** (31 << 0)
* **Texture ID:** 31
* **Price:** 300

### Beating Bomb
* **Internal ID:** (32 << 0)
* **Texture ID:** 32
* **Price:** 200

### Heartworm
* **Internal ID:** (33 << 0)
* **Texture ID:** 33
* **Price:** 200

### Friends 'til the End
* **Internal ID:** (34 << 0)
* **Texture ID:** 34
* **Price:** 200

### Diet Pills
* **Internal ID:** (35 << 0)
* **Texture ID:** 35
* **Price:** 200

### Soap Bar
* **Internal ID:** (36 << 0)
* **Texture ID:** 36
* **Price:** 100

### Ghost Bullet
* **Internal ID:** (37 << 0)
* **Texture ID:** 37
* **Price:** 500

### Super Shroom
* **Internal ID:** (38 << 0)
* **Texture ID:** 38
* **Price:** 300

### Double Slurp Cup
* **Internal ID:** (39 << 0)
* **Texture ID:** 39
* **Price:** 100

### Ancient Tome
* **Internal ID:** (40 << 0)
* **Texture ID:** 40
* **Price:** 300

### Gemini
* **Internal ID:** (41 << 0)
* **Texture ID:** 41
* **Price:** 200

### Gold Ring
* **Internal ID:** (42 << 0)
* **Texture ID:** 42
* **Price:** 200

### The First Dime
* **Internal ID:** (43 << 0)
* **Texture ID:** 43
* **Price:** 100

### Half Heart Locket
* **Internal ID:** (44 << 0)
* **Texture ID:** 44
* **Price:** 300

### Sledgehammer
* **Internal ID:** (45 << 0)
* **Texture ID:** 45
* **Price:** 300

### Bait
* **Internal ID:** (46 << 0)
* **Texture ID:** 46
* **Price:** 300

### Rat Poison
* **Internal ID:** (47 << 0)
* **Texture ID:** 47
* **Price:** 300

### Friday Night Pumpkin
* **Internal ID:** (48 << 0)
* **Texture ID:** 48
* **Price:** 300

### Kitchener Leslie's Lady
* **Internal ID:** (49 << 0)
* **Texture ID:** 49
* **Price:** 300

### Bullet Brain
* **Internal ID:** (50 << 0)
* **Texture ID:** 50
* **Price:** 200

### Ammo Recycler
* **Internal ID:** (51 << 0)
* **Texture ID:** 51
* **Price:** 200

### Stockpile
* **Internal ID:** (52 << 0)
* **Texture ID:** 52
* **Price:** 300

### Aura of Ammunition
* **Internal ID:** (53 << 0)
* **Texture ID:** 53
* **Price:** 200

### Lead Gut
* **Internal ID:** (54 << 0)
* **Texture ID:** 54
* **Price:** 300

### Mercury Blob
* **Internal ID:** (55 << 0)
* **Texture ID:** 55
* **Price:** 300

### Medkit
* **Internal ID:** (56 << 0)
* **Texture ID:** 56
* **Price:** 500

### Ambrosia
* **Internal ID:** (57 << 0)
* **Texture ID:** 57
* **Price:** 300

### Trade-in Receipt
* **Internal ID:** (58 << 0)
* **Texture ID:** 58
* **Price:** 200

### Milkbar Lads T-Shirt
* **Internal ID:** (59 << 0)
* **Texture ID:** 59
* **Price:** 100

### Edible Bullets
* **Internal ID:** (60 << 0)
* **Texture ID:** 60
* **Price:** 200

### Gun Nut
* **Internal ID:** (61 << 0)
* **Texture ID:** 61
* **Price:** 300

### Revenge Served Cold
* **Internal ID:** (62 << 0)
* **Texture ID:** 62
* **Price:** 200

### Blacksmith's Anvil
* **Internal ID:** (63 << 0)
* **Texture ID:** 63
* **Price:** 300

### Surprise Confetti
* **Internal ID:** (64 << 0)
* **Texture ID:** 64
* **Price:** 300

### Heart of Steel
* **Internal ID:** (65 << 0)
* **Texture ID:** 65
* **Price:** 300

### Magnifying Glass
* **Internal ID:** (66 << 0)
* **Texture ID:** 66
* **Price:** 200

### Paycheck
* **Internal ID:** (67 << 0)
* **Texture ID:** 67
* **Price:** 200

### Coupon
* **Internal ID:** (68 << 0)
* **Texture ID:** 68
* **Price:** 300

### Fancy Shield
* **Internal ID:** (69 << 0)
* **Texture ID:** 69
* **Price:** 300

### Chocolate Bunny
* **Internal ID:** (70 << 0)
* **Texture ID:** 70
* **Price:** 100

### Caramel Bunny
* **Internal ID:** (71 << 0)
* **Texture ID:** 71
* **Price:** 100

### Marshmallow Bunny
* **Internal ID:** (72 << 0)
* **Texture ID:** 72
* **Price:** 100

### Butterscotch Bunny
* **Internal ID:** (73 << 0)
* **Texture ID:** 73
* **Price:** 100

### Peanut Butter Bunny
* **Internal ID:** (74 << 0)
* **Texture ID:** 74
* **Price:** 100

### Rainbow Bunny
* **Internal ID:** (75 << 0)
* **Texture ID:** 75
* **Price:** 300

### Momma's Cookies
* **Internal ID:** (76 << 0)
* **Texture ID:** 76
* **Price:** 200

### Broken Mirror
* **Internal ID:** (77 << 0)
* **Texture ID:** 77
* **Price:** 200

### Roids
* **Internal ID:** (78 << 0)
* **Texture ID:** 78
* **Price:** 300

### Penetrating Eye
* **Internal ID:** (79 << 0)
* **Texture ID:** 79
* **Price:** 200

### Revengeance
* **Internal ID:** (80 << 0)
* **Texture ID:** 80
* **Price:** 200

### Ace of Spades
* **Internal ID:** (81 << 0)
* **Texture ID:** 81
* **Price:** 300

### Ace of Clubs
* **Internal ID:** (82 << 0)
* **Texture ID:** 82
* **Price:** 300

### Ace of Hearts
* **Internal ID:** (83 << 0)
* **Texture ID:** 83
* **Price:** 300

### Ace of Diamonds
* **Internal ID:** (84 << 0)
* **Texture ID:** 84
* **Price:** 300

### Ace of Aces
* **Internal ID:** (85 << 0)
* **Texture ID:** 85
* **Price:** 500

### Jelly Bean Box
* **Internal ID:** (86 << 0)
* **Texture ID:** 86
* **Price:** 200

### Guardian Angel
* **Internal ID:** (87 << 0)
* **Texture ID:** 87
* **Price:** 300

### Backup
* **Internal ID:** (88 << 0)
* **Texture ID:** 88
* **Price:** 500

### Rubber Boot
* **Internal ID:** (89 << 0)
* **Texture ID:** 89
* **Price:** 300

### Spiked Boot
* **Internal ID:** (90 << 0)
* **Texture ID:** 90
* **Price:** 300

### King's Crown
* **Internal ID:** (91 << 0)
* **Texture ID:** 91
* **Price:** 300

### Queen's Crown
* **Internal ID:** (92 << 0)
* **Texture ID:** 92
* **Price:** 300

### Jester's Cap
* **Internal ID:** (93 << 0)
* **Texture ID:** 93
* **Price:** 500

### Scope
* **Internal ID:** (94 << 0)
* **Texture ID:** 94
* **Price:** 200

### Modding Kit 1
* **Internal ID:** (95 << 0)
* **Texture ID:** 95
* **Price:** 300

### Modding Kit 2
* **Internal ID:** (96 << 0)
* **Texture ID:** 96
* **Price:** 300

### Snowglobe
* **Internal ID:** (97 << 0)
* **Texture ID:** 97
* **Price:** 300

### Candy Cane
* **Internal ID:** (98 << 0)
* **Texture ID:** 98
* **Price:** 200

### Peapod
* **Internal ID:** (99 << 0)
* **Texture ID:** 99
* **Price:** 200

### Blood Money
* **Internal ID:** (100 << 0)
* **Texture ID:** 100
* **Price:** 200

### Blood Bullets
* **Internal ID:** (101 << 0)
* **Texture ID:** 101
* **Price:** 200

### Chicken Ramen
* **Internal ID:** (102 << 0)
* **Texture ID:** 102
* **Price:** 200

### Beef Ramen
* **Internal ID:** (103 << 0)
* **Texture ID:** 103
* **Price:** 200

### Pork Ramen
* **Internal ID:** (104 << 0)
* **Texture ID:** 104
* **Price:** 200

### Shrimp Ramen
* **Internal ID:** (105 << 0)
* **Texture ID:** 105
* **Price:** 200

### Porcupine Needle
* **Internal ID:** (106 << 0)
* **Texture ID:** 106
* **Price:** 300

### Wandering Star
* **Internal ID:** (107 << 0)
* **Texture ID:** 107
* **Price:** 300

### Ancient Urn
* **Internal ID:** (108 << 0)
* **Texture ID:** 108
* **Price:** 100

### Christmas Gift
* **Internal ID:** (109 << 0)
* **Texture ID:** 109
* **Price:** 300

### Mr. Moneybags
* **Internal ID:** (110 << 0)
* **Texture ID:** 110
* **Price:** 200

### Signed Bat
* **Internal ID:** (111 << 0)
* **Texture ID:** 111
* **Price:** 100

### Chaos Token
* **Internal ID:** (112 << 0)
* **Texture ID:** 112
* **Price:** 500

### Mitosis
* **Internal ID:** (113 << 0)
* **Texture ID:** 113
* **Price:** 200

### Fake Puke
* **Internal ID:** (114 << 0)
* **Texture ID:** 114
* **Price:** 200

### Rusty Nail
* **Internal ID:** (115 << 0)
* **Texture ID:** 115
* **Price:** 200

### Arrow
* **Internal ID:** (116 << 0)
* **Texture ID:** 116
* **Price:** 100

### Tragedy
* **Internal ID:** (117 << 0)
* **Texture ID:** 117
* **Price:** 200

### Comedy
* **Internal ID:** (118 << 0)
* **Texture ID:** 118
* **Price:** 200

### Salt Shaker
* **Internal ID:** (119 << 0)
* **Texture ID:** 119
* **Price:** 300

### Pepper Shaker
* **Internal ID:** (120 << 0)
* **Texture ID:** 120
* **Price:** 300

### Bandolier
* **Internal ID:** (121 << 0)
* **Texture ID:** 121
* **Price:** 300

### Sandals of Hermes
* **Internal ID:** (122 << 0)
* **Texture ID:** 122
* **Price:** 100

### Sugar?
* **Internal ID:** (123 << 0)
* **Texture ID:** 123
* **Price:** 300

### Holy Aura
* **Internal ID:** (124 << 0)
* **Texture ID:** 124
* **Price:** 300

### Tax Forms
* **Internal ID:** (125 << 0)
* **Texture ID:** 125
* **Price:** 300

### Raging Fire
* **Internal ID:** (126 << 0)
* **Texture ID:** 126
* **Price:** 200

### Unreliable Angel
* **Internal ID:** (127 << 0)
* **Texture ID:** 127
* **Price:** 200

### Big Spender
* **Internal ID:** (129 << 0)
* **Texture ID:** 129
* **Price:** 300

### Magic Carpet
* **Internal ID:** (128 << 0)
* **Texture ID:** 128
* **Price:** 300

### Weird Magazine
* **Internal ID:** (130 << 0)
* **Texture ID:** 130
* **Price:** 300

### Slime
* **Internal ID:** (131 << 0)
* **Texture ID:** 131
* **Price:** 300

### Darts
* **Internal ID:** (132 << 0)
* **Texture ID:** 132
* **Price:** 300

### Breezepods
* **Internal ID:** (133 << 0)
* **Texture ID:** 133
* **Price:** 100

### Fake Poo
* **Internal ID:** (134 << 0)
* **Texture ID:** 134
* **Price:** 500

### Old Reel
* **Internal ID:** (135 << 0)
* **Texture ID:** 135
* **Price:** 100

### Funsticks
* **Internal ID:** (136 << 0)
* **Texture ID:** 136
* **Price:** 500

### Witch-B-Gone
* **Internal ID:** (137 << 0)
* **Texture ID:** 137
* **Price:** 300

### Point Card
* **Internal ID:** (138 << 0)
* **Texture ID:** 138
* **Price:** 300

### BTGO
* **Internal ID:** (139 << 0)
* **Texture ID:** 139
* **Price:** 300

### Duplicator
* **Internal ID:** (140 << 0)
* **Texture ID:** 140
* **Price:** 500

### Bigger Bullets
* **Internal ID:** (141 << 0)
* **Texture ID:** 141
* **Price:** 100

### X Marks the Spot
* **Internal ID:** (142 << 0)
* **Texture ID:** 142
* **Price:** 100

### Compass
* **Internal ID:** (143 << 0)
* **Texture ID:** 143
* **Price:** 100

### Chrysus Medallion
* **Internal ID:** (144 << 0)
* **Texture ID:** 144
* **Price:** 500

### Glass Eye
* **Internal ID:** (145 << 0)
* **Texture ID:** 145
* **Price:** 300

### Destructive Aura
* **Internal ID:** (146 << 0)
* **Texture ID:** 146
* **Price:** 300

### Dumbbell
* **Internal ID:** (147 << 0)
* **Texture ID:** 147
* **Price:** 200

### Bloodthirst
* **Internal ID:** (148 << 0)
* **Texture ID:** 148
* **Price:** 500

### Glory Box
* **Internal ID:** (149 << 0)
* **Texture ID:** 149
* **Price:** 500

### Power Bottle
* **Internal ID:** (150 << 0)
* **Texture ID:** 150
* **Price:** 200

### UFO
* **Internal ID:** (151 << 0)
* **Texture ID:** 151
* **Price:** 300

### Super Glue
* **Internal ID:** (152 << 0)
* **Texture ID:** 152
* **Price:** 500

### Holster
* **Internal ID:** (153 << 0)
* **Texture ID:** 153
* **Price:** 500

### Buzzy
* **Internal ID:** (154 << 0)
* **Texture ID:** 154
* **Price:** 300

### Busted Microwave
* **Internal ID:** (155 << 0)
* **Texture ID:** 155
* **Price:** 200

### Rocket Shells
* **Internal ID:** (156 << 0)
* **Texture ID:** 156
* **Price:** 200

### Rusty Gun
* **Internal ID:** (157 << 0)
* **Texture ID:** 157
* **Price:** 500

### Rusty Key
* **Internal ID:** (158 << 0)
* **Texture ID:** 158
* **Price:** 500

### Dead Eye
* **Internal ID:** (159 << 0)
* **Texture ID:** 159
* **Price:** 300

### Drone Buddy
* **Internal ID:** (160 << 0)
* **Texture ID:** 160
* **Price:** 300

### Satellite Strike
* **Internal ID:** (161 << 0)
* **Texture ID:** 161
* **Price:** 300

### Super Finger!
* **Internal ID:** (162 << 0)
* **Texture ID:** 162
* **Price:** 300

### Second Chance?
* **Internal ID:** (163 << 0)
* **Texture ID:** 163
* **Price:** 500

### X-Ray
* **Internal ID:** (164 << 0)
* **Texture ID:** 164
* **Price:** 500

### Glow Sticks
* **Internal ID:** (165 << 0)
* **Texture ID:** 165
* **Price:** 200

### Flashbangs
* **Internal ID:** (166 << 0)
* **Texture ID:** 166
* **Price:** 200

### Pocket Launcher
* **Internal ID:** (167 << 0)
* **Texture ID:** 167
* **Price:** 200

### Mutagen
* **Internal ID:** (168 << 0)
* **Texture ID:** 168
* **Price:** 200

### Rotten Melon
* **Internal ID:** (169 << 0)
* **Texture ID:** 169
* **Price:** 200

### error
* **Internal ID:** (170 << 0)
* **Texture ID:** 170
* **Price:** 200

### Sorcery for Dummies
* **Internal ID:** (171 << 0)
* **Texture ID:** 171
* **Price:** 500

### Tiny Wallet
* **Internal ID:** (172 << 0)
* **Texture ID:** 172
* **Price:** 200

### Globe
* **Internal ID:** (173 << 0)
* **Texture ID:** 173
* **Price:** 300

### IED
* **Internal ID:** (174 << 0)
* **Texture ID:** 174
* **Price:** 100

### Eviction Notice
* **Internal ID:** (175 << 0)
* **Texture ID:** 175
* **Price:** 300

### Au
* **Internal ID:** (176 << 0)
* **Texture ID:** 176
* **Price:** 300

### Shiny Pocket Watch
* **Internal ID:** (177 << 0)
* **Texture ID:** 177
* **Price:** 200

### Eggy
* **Internal ID:** (178 << 0)
* **Texture ID:** 178
* **Price:** 200

### Handsaw
* **Internal ID:** (179 << 0)
* **Texture ID:** 179
* **Price:** 300

### Silver Soul
* **Internal ID:** (180 << 0)
* **Texture ID:** 180
* **Price:** 100

### Baby Chunks
* **Internal ID:** (181 << 0)
* **Texture ID:** 181
* **Price:** 300

### Heatseeker
* **Internal ID:** (182 << 0)
* **Texture ID:** 182
* **Price:** 200

### Dummy
* **Internal ID:** (183 << 0)
* **Texture ID:** 183
* **Price:** 200

### Item Refresher
* **Internal ID:** (184 << 0)
* **Texture ID:** 184
* **Price:** 300

### Weapon Refresher
* **Internal ID:** (185 << 0)
* **Texture ID:** 185
* **Price:** 300

### Insurance Card
* **Internal ID:** (186 << 0)
* **Texture ID:** 186
* **Price:** 100

### Yellow Fedora
* **Internal ID:** (187 << 0)
* **Texture ID:** 187
* **Price:** 100

### VIP Pass
* **Internal ID:** (188 << 0)
* **Texture ID:** 188
* **Price:** 500

### Lucky Dice
* **Internal ID:** (189 << 0)
* **Texture ID:** 189
* **Price:** 300

### Private Eye
* **Internal ID:** (190 << 0)
* **Texture ID:** 190
* **Price:** 500

### Purple Umbrella
* **Internal ID:** (191 << 0)
* **Texture ID:** 191
* **Price:** 300

### Monster Snacks
* **Internal ID:** (192 << 0)
* **Texture ID:** 192
* **Price:** 300

### Forever Flame
* **Internal ID:** (193 << 0)
* **Texture ID:** 193
* **Price:** 500

### Ultra Hot Pepper
* **Internal ID:** (194 << 0)
* **Texture ID:** 194
* **Price:** 200

### Tasty Treat
* **Internal ID:** (195 << 0)
* **Texture ID:** 195
* **Price:** 200

### Combustophile
* **Internal ID:** (196 << 0)
* **Texture ID:** 196
* **Price:** 200

### Toxic Barrel
* **Internal ID:** (197 << 0)
* **Texture ID:** 197
* **Price:** 200

### Gas Mask
* **Internal ID:** (198 << 0)
* **Texture ID:** 198
* **Price:** 300

### Hourglass
* **Internal ID:** (199 << 0)
* **Texture ID:** 199
* **Price:** 100

### Stethoscope
* **Internal ID:** (200 << 0)
* **Texture ID:** 200
* **Price:** 300

### Big Heart
* **Internal ID:** (201 << 0)
* **Texture ID:** 201
* **Price:** 200

### Brass Knuckle
* **Internal ID:** (202 << 0)
* **Texture ID:** 202
* **Price:** 200

### Party Pinata
* **Internal ID:** (203 << 0)
* **Texture ID:** 203
* **Price:** 500

### Rotten Nanner
* **Internal ID:** (204 << 0)
* **Texture ID:** 204
* **Price:** 10000 (Never Sells)

### Funky Syringe
* **Internal ID:** (205 << 0)
* **Texture ID:** 205
* **Price:** 10000 (Never Sells)

### Gold Kernel
* **Internal ID:** (206 << 0)
* **Texture ID:** 206
* **Price:** 10000 (Never Sells)

### Dead Rat
* **Internal ID:** (207 << 0)
* **Texture ID:** 207
* **Price:** 10000 (Never Sells)

### Smashed Glass
* **Internal ID:** (208 << 0)
* **Texture ID:** 208
* **Price:** 10000 (Never Sells)

### Flies
* **Internal ID:** (209 << 0)
* **Texture ID:** 209
* **Price:** 10000 (Never Sells)

### Toilet Paper
* **Internal ID:** (210 << 0)
* **Texture ID:** 210
* **Price:** 100

### Victory Remains
* **Internal ID:** (211 << 0)
* **Texture ID:** 211
* **Price:** 200

### Lead
* **Internal ID:** (212 << 0)
* **Texture ID:** 212
* **Price:** 200

### Smiley Pot
* **Internal ID:** (213 << 0)
* **Texture ID:** 213
* **Price:** 200

### The Needle
* **Internal ID:** (214 << 0)
* **Texture ID:** 214
* **Price:** 100

### Leech Pact
* **Internal ID:** (215 << 0)
* **Texture ID:** 215
* **Price:** 300

### The Diaper
* **Internal ID:** (216 << 0)
* **Texture ID:** 216
* **Price:** 200

### Wet Wipes
* **Internal ID:** (217 << 0)
* **Texture ID:** 217
* **Price:** 200

### Elevator Button
* **Internal ID:** (218 << 0)
* **Texture ID:** 218
* **Price:** 500

### The Vault
* **Internal ID:** (219 << 0)
* **Texture ID:** 219
* **Price:** 100

### Fuzzy Dice
* **Internal ID:** (220 << 0)
* **Texture ID:** 220
* **Price:** 200

### Get Dizzy
* **Internal ID:** (221 << 0)
* **Texture ID:** 221
* **Price:** 100

### Robot Head
* **Internal ID:** (222 << 0)
* **Texture ID:** 222
* **Price:** 300

### Gully
* **Internal ID:** (223 << 0)
* **Texture ID:** 223
* **Price:** 300

### Curve Ball
* **Internal ID:** (224 << 0)
* **Texture ID:** 224
* **Price:** 100

### Kevlar Backpack
* **Internal ID:** (225 << 0)
* **Texture ID:** 225
* **Price:** 300

### Purple Baby
* **Internal ID:** (226 << 0)
* **Texture ID:** 226
* **Price:** 200

### Trigger Finger
* **Internal ID:** (227 << 0)
* **Texture ID:** 227
* **Price:** 200

### Sudden Death
* **Internal ID:** (228 << 0)
* **Texture ID:** 228
* **Price:** 300

### Calendar
* **Internal ID:** (229 << 0)
* **Texture ID:** 229
* **Price:** 200

**TO DO: Document Arguments 6 and 7 if they are actually used.**