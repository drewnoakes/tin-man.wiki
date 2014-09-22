The Nao robot is the current model for agents in the competitive RoboCup 3D Simulated Soccer league.

# Code

In TinMan, the class [NaoBody](https://github.com/drewnoakes/tin-man/blob/master/TinMan/NaoBody.cs) represents this agent model and provides named properties for accessing the hinges.  This class also models restrictions upon each hinge's angular range.

# Anatomy

The Nao agent has 22 degrees of freedom (DOF) via its 22 hinges.  Each hinge is referred to by its name in code.

## Hinges

This diagram shows the assignment of hinge names across the agent's body.  In the posture shown, all joints are at zero degrees.

![Nao Joints](img/tin-man-nao-joints.jpg)

Another diagram showing hinge labels and orientations has been created by Stefan Glaser:

![Nao Joints](img/nao-joints-small.png)

View [large PNG](img/nao-joints.png), [SVG](img/nao-joints.svg).

## Body Parts

This diagram, also by Stefan Glaser, shows the various body parts in box form:

[Nao Box Model](img/nao-boxmodel-small.png)

View [large PNG](img/nao-boxmodel.png), [SVG](/nao-boxmodel.svg).
