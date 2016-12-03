# Overview
This is a web-based system to track payments made by players in a 5-a-side squad. 

## Implementation

### Requirements
The system will store a list of players
The system will allow the user to maintain the list of players
The system will store a history of matches
The system will allow the user to maintain a list of matches
The system will allow the user to add players to matches, in their respective teams
The system will allow the user to record payments by players
The system will be able to calculate credits/debits on a player basis

## Data model

Player: PlayerID,Name,Balance  
Team: TeamID,MatchID,Player1,Player1_Paid,Player2,Player2_Paid,Player3,Player3_Paid,Player4,Player4_Paid,Player5,Player5_Paid,..Player10  
Match: MatchID,Team1ID,Team2ID,Date,Score

 

