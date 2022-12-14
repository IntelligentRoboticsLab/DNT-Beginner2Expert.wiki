This page gives an overview of the rules for the RoboCup.

# Set up
- Field lines
- Where to place the robot
- Game structure + Game states
### Game states and Game Flow
Robots hebben acht mogelijke states waar ze bij kunnen voor of tijdens een wedstijd. De chestbutton van de robot geeft per state een andere kleur aan, daaraan is snel te herkennen in welke state een robot staat.
 
**Unstiff**. (blauw knipperende chestbutton) Om de robot veilig te verplaatsen. Als alle drie de headbuttons worden ingedrukt moet de robot in een veilige zithouding gaan zitten. Dit moet vanuit elke game-state bereikbaar zijn. Robots mogen in deze staat niet bewegen.

**Initial**. (Chestbutton uit) Robots mogen na opstaan vrij bewegen. Als je nu kort de chestbutton indrukt, wordt de robot gepennelised. In deze state worden de robot op hun startposities neergezet. 

**Ready**. (Chestbutton blauw) In de state lopen de robot naar hun positie op het veld. Hier hebben ze 45 seconden voor. De hoofdscheidsrechter mag dit eerder stoppen, als er geen beweging meer in zit.

**Set**. (Chestbutton geel) Robots staan stil en wachten op het 'playing' signaal vanuit de gamecontroller.

**Playing**. (Chestbuttion groen) Robots spelen voetbal. Een druk op de chestbutton zorgt dat ze penelised worden. 

**Penelised**. (Chestbutton rood) Robots staan stil en en mogen op geen enkele manier bewegen.

**Finished**. (Chestbutton uit) Wedstijd is afgelopen en robots moeten uit zichzelf gaan zitten.


# Rules

- Pushing
  - Pushing penalty
  - Foul penalty
- Ball holding
- Leaving the field
- Penalty box
- Field lines
- Goal lines


# Tasks

## Head Referee
The head referee is in charge of the game. The head referee makes the decisions and those decisions are valid, final and can not be changed afterwards under any circumstance. 

### Responsibilities
- Starting the match (in charge of whistle)
- Call out violations of the rules
- Determine when a goal is scored
- Determine when the ball is out of bounds
- Potential communication with the team leaders
- Only one allowed to handle the ball in situations where it's absolutely necessary
- May perform tasks of the assistant referees if they are otherwise occupied


## Assistant Referee

### Responsibilities
Removing robots from the field in case of a foul/push or other 
Turning around robots when they are returning to the field
Pointing out possible violations of the rules to the head ref(for example: a robot leaving the field while the head referee is focussed on a different part of the game)

## GameController Operator


### Responsibilities
- Penalize robots when the head refs makes a call.
- Signal changes in game states
- Inform assistant referees about ending time penalties
- Announce when ball is in play

