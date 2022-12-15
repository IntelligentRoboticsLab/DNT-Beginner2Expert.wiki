This page gives an overview of the rules for the RoboCup.

# Set up
- Field lines
- Where to place the robot
- Game structure + Game states
### Game states and Game Flow
There are eight possible states for the robots in which the robots can be before and during the match. The current robot state is indicated by the color on the chestbutton, making it possible to quickly recognize the state of the robot. 
 
**Unstiff**. (Blue blinking chestbutton) This state is used to safely move the robot. When all three touch sensors on top of the robot are pressed, the robot will safely sit down. This state has to be reachable from every other robot states. Robots are not allowed to move while they are in this state. 

**Initial**. (Chestbutton off) While in this state, the robot is not allowed to move besides from the initial standup. In this state it is possible to penalize the robot by quickly pressing its chestbutton. 

**Ready**. (Chestbutton blue) This state allows the robot to walk to their own legal position for a kickoff or penalty. The robot will remain in this state for 45 seconds for a kickoff, 30 seconds for a penalty or untill the headreferee decides that there is no significant progression anymore. 

**Set**. (Chestbutton yellow) In this state, the robots stop walking and wait for the kickoff or penalty kick. Illegally positioned robots will be penalized. Robots are allowed to move there heads or get up if they fell down, but if they move anyfurther they will be penelized. 

**Playing**. (Chestbutton green) The robots will play soccer while in this state. They can also be penelized by quickly pressing the chestbutton.

**Penelised**. (Chestbutton red) When in this state, the robot is not allowed to move in any fashion. By quickly pressing the chestbutton, the robot will return to the play state.

**Finished**. (Chestbutton off) The game is at halftime or finished and the robots. At this time the robots have to sit down. 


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
The assistant referee has the responsibilty of removing penelized robots from the field and turning them around when the GameController operator gives a signal. Apart from this the assistant referees exclusively have to listen too the head referee. 

### Responsibilities
- Removing robots from the field in case of a foul/push or other 
- Turning around robots when they are returning to the field
- Pointing out possible violations of the rules to the head ref(for example: a robot leaving the field while the head referee is focussed on a different part of the game)

## GameController Operator
The GameController operator is responsible for the GameController. The GameController is software controlling the states of the game and making sure that the robots are penelized when called by the Head Referee. This is done by using the GameController interface. 

### Responsibilities
- Penalize robots when the head refs makes a call.
- Signal changes in game states
- Inform assistant referees about ending time penalties
- Announce when ball is in play

