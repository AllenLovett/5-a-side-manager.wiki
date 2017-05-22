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

Player: PlayerID,Name,Email,Status  
Team: TeamID,MatchID,Player1,Player2,Player3,Player4,Player5,Player6,Player7,Player8,Player9,Player10  
Match: MatchID,Team1ID,Team2ID,Date,Score,MOTMID
Payment: PaymentID,PlayerID,Date,Type,Method,Amount,Notes  

## Methods
1. Create/Update/Delete Player
2. Create/Update/Delete Match
3. Create/Update/Delete Team
4. Create/Update/Delete Payment

