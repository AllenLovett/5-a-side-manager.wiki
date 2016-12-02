# Overview
This is a web-based system to track payments made by players in a 5-a-side squad. 

## Implementation

### Entities
* players 
* matches

### Requirements
The system will store a list of players
The system will allow the user to maintain the list of players
The system will store a history of matches
The system will allow the user to maintain a list of matches
The system will allow the user to add players to matches, in their respective teams
The system will allow the user to record payments by players
The system will be able to calculate credits/debits on a player basis

## Data model

### ERD
TODO: Upload ERD here

### Model Attributes

Player: PlayerID,Name,Balance
Team: TeamID,Team,Players
Match: MatchID,Team1ID,Team2ID,Date,Score  

