import pandas as pd

game_data = {
   
    'Title': [
        'Lords Of The Fallen',
        'Elden Ring',
        'Dark Souls',
        'Expedition 33',
        'Bloodborne',
        'Sekiro',
        'Lies of P',
        'Nine Sols',
        'Hollow Knight',
        'Neva'
    ],

    'Genre': [
        'Action RPG',
        'Action RPG',
        'Action RPG',
        'Indie RPG',
        'Action RPG',
        'Action Adventure',
        'Action RPG',
        '2D Action Platformer',
        'Metroidvania',
        'Puzzle Adventure'
    ],

    'Release Year': [
        2023,
        2022,
        2011,
        2025,
        2015,
        2019,
        2023,
        2024,
        2017,
        2024
    ],

    'Developer': [
        'HexWorks',
        'FromSoftware',
        'FromSoftware',
        'Sandfall Interactive',
        'FromSoftware',
        'FromSoftware',
        'Round8 Studio',
        'Red Candle Games',
        'Team Cherry',
        'Nomada Studio'
    ],

    'Platform': [
        ['PC', 'PS5', 'Xbox Series X'],
        ['PC', 'PS4', 'PS5', 'Xbox Series X'],
        ['PC', 'PS3', 'PS4', 'Xbox 360', 'Xbox One', 'Nintendo Switch'],
        ['PC', 'PS5', 'Xbox Series X'],
        ['PS4', 'PS5', 'Xbox One'],
        ['PC', 'PS4', 'Xbox One'],
        ['PC', 'PS4', 'PS5', 'Xbox One', 'Xbox Series X'],
        ['PC', 'PS4', 'PS5', 'Xbox One', 'Xbox Series X', 'Nintendo Switch'],
        ['PC', 'PS4', 'PS5', 'Xbox One', 'Xbox Series X', 'Nintendo Switch'],
        ['PC', 'PS5', 'Nintendo Switch', 'Xbox Series X', 'MacOS']
    ],

    'Combat Style': [
        'Soulslike melee combat',
        'Strategic action combat',
        'Classic Soulslike melee',
        'Hybrid turn-based / real-time',
        'Aggressive, fast-paced combat',
        'Precision deflection and posture breaking',
        'Soulslike with precision parries',
        '2D precision combat with deflections',
        'Fast 2D melee with mobility and timing',
        'Timing-based combat with narrative focus'
    ],

    'Difficulty Rating': [
        5,      # Converted from 3/6 → approx 5/10
        7,
        6,
        6,
        8.5,
        10,
        8,
        7.5,
        8,
        3
    ],

    'Main Protagonist': [
        'Harkin',
        'Tarnished',
        'Chosen Undead',
        'Maelle',
        'Hunter',
        'Wolf',
        'P',
        'Yi',
        'The Knight',
        'Neva'
    ],

    'Stats': [
        ['Strength', 'Agility', 'Endurance', 'Vitality', 'Radiance', 'Inferno'],
        ['Vigor', 'Mind', 'Endurance', 'Strength', 'Dexterity', 'Intelligence', 'Faith', 'Arcane'],
        ['Vitality', 'Attunement', 'Endurance', 'Strength', 'Dexterity', 'Intelligence', 'Faith', 'Luck'],
        ['Vitality', 'Might', 'Agility', 'Defense', 'Luck'],
        ['Strength', 'Skill', 'Arcane', 'Bloodtinge'],
        ['Attack Power', 'Vitality', 'Posture', 'Sen', 'Drop Rate'],
        ['Vitality', 'Vigor', 'Capacity'],
        ['Vitality', 'Deflection Meter', 'Chi', 'Stance'],
        ['Vitality', 'Soul Meter', 'Charms'],
        ['Vitality', 'Companion Interaction', 'Agility']
    ],

    'Playable_classes': [
        ['Condemned', 'Hollowed Knight', 'Orian Preacher', 'Blackfeather Ranger', 'Dark Crusader', 'Lord', 'Putrid Child'],
        ['Hero', 'Bandit', 'Astrologer', 'Warrior', 'Prisoner', 'Confessor', 'Wretch', 'Vagabond', 'Prophet', 'Samurai', 'Heavy Knight'],
        ['Warrior', 'Knight', 'Wanderer', 'Thief', 'Bandit', 'Hunter', 'Sorcerer', 'Cleric', 'Deprived'],
        ['Gustave', 'Lune', 'Maelle', 'Sciel', 'Verso', 'Monoco'],
        ['Standard Hunter', 'Heavy Hunter', 'Sword and Heavy Attack Hunter', 'Agile Hunter'],
        ['Aggressive Deflector', 'Prosthetic User', 'Stealth Player', 'Combat Arts Focus', 'Balanced'],
        ['Path of the Sweeper', 'Path of the Bastard', 'Path of the Cricket'],
        ['Parry Focus', 'Talisman Build', 'Aggressive Rush', 'Balanced', 'Exploration Build'],
        ['Spell Bound', 'Nail Build', 'Hybrid', 'Charm Tank', 'Speedrun Build'],
        ['Alba']
    ]
}

game_data = pd.DataFrame(game_data)
print(game_data)
