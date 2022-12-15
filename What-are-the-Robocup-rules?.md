This page gives an overview of the rules for the RoboCup.

# Set up
- Field lines
- Where to place the robot
- Game structure + Game states
### Game states and Game Flow
Robots hebben acht mogelijke states waar ze bij kunnen voor of tijdens een wedstijd. De chestbutton van de robot geeft per state een andere kleur aan, daaraan is snel te herkennen in welke state een robot staat.

There are eight possible states for the robots in which the robots can be before and during the match. The current robot state is indicated by the color on the chestbutton, making it possible to quickly recognize the state of the robot. 
 
**Unstiff**. (blauw knipperende chestbutton) Om de robot veilig te verplaatsen. Als alle drie de headbuttons worden ingedrukt moet de robot in een veilige zithouding gaan zitten. Dit moet vanuit elke game-state bereikbaar zijn. Robots mogen in deze staat niet bewegen.

(Blue blinking chestbutton) This state is used to safely move the robot. When all three touch sensors on top of the robot are pressed, the robot will safely sit down. This state has to be reachable from every other robot states. Robots are not allowed to move while they are in this state. 

**Initial**. (Chestbutton uit) Robots mogen na opstaan vrij bewegen. Als je nu kort de chestbutton indrukt, wordt de robot gepennelised. In deze state worden de robot op hun startposities neergezet. 

(Chestbutton off) While in this state, the robot is not allowed to move besides from the initial standup. In this state it is possible to penalize the robot by quickly pressing its chestbutton. 

**Ready**. (Chestbutton blauw) In de state lopen de robot naar hun positie op het veld. Hier hebben ze 45 seconden voor. De hoofdscheidsrechter mag dit eerder stoppen, als er geen beweging meer in zit.

(Chestbutton blue) This state allows the robot to walk to their own legal position for a kickoff or penalty. The robot will remain in this state for 45 seconds for a kickoff, 30 seconds for a penalty or untill the headreferee decides that there is no significant progression anymore. 

**Set**. (Chestbutton geel) Robots staan stil en wachten op het 'playing' signaal vanuit de gamecontroller.

(Chestbutton yellow) In this state, the robots stop walking and wait for the kickoff or penalty kick. Illegally positioned robots will be penalized. Robots are allowed to move there heads or get up if they fell down, but if they move anyfurther they will be penelized. 

**Playing**. (Chestbuttion groen) Robots spelen voetbal. Een druk op de chestbutton zorgt dat ze penelised worden. 

(Chestbutton green) The robots will play soccer while in this state. They can also be penelized by quickly pressing the chestbutton.

**Penelised**. (Chestbutton rood) Robots staan stil en en mogen op geen enkele manier bewegen.

(Chestbutton red) When in this state, the robot is not allowed to move in any fashion. By quickly pressing the chestbutton, the robot will return to the play state.

**Finished**. (Chestbutton uit) Wedstijd is afgelopen en robots moeten uit zichzelf gaan zitten.

(Chestbutton off) 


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

