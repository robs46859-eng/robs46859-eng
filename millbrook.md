# Millbrook Crossing · Testing a miniature golf course in C#

A hole can look playable while a small lip, narrow gap or strip of water makes it impossible to finish. I wanted a way to check course edits before loading a scene on a phone.

## Separate the view from the rules

I keep the ball model in course coordinates. Unity handles tabletop placement, camera movement and presentation. The simulation reads a sampled grid of surface heights, terrain types and distances to walls. Moving the tabletop changes the view without changing the rules of a shot.

The model interpolates height and wall distance between samples. Terrain type comes from a single cell. That distinction matters at the edge of water. A slope varies continuously, while a water penalty is a discrete decision. When a ball enters water, the model adds a penalty stroke and returns it to the previous lie.

## Check a route, then check a shot

1. Starting at the cup, walk neighboring grid cells backward. Discard water and cells that leave too little clearance for the ball. The resulting distances give the shot search a direction.
2. From the tee, try a repeatable sequence of angles and power levels. Advance the ball in steps of 1/120 second. Reject shots that incur penalties or finish outside the reachable region.
3. Prefer a resting point closer to the cup along the grid, with room away from the walls. Repeat until the ball sinks or the search reaches its budget.

A connected path only shows that space exists. A simulated shot also has to reach that space with the right speed and direction.

## What I verified

A standalone .NET 10 run used the C# ball model and course logic with the Unity presentation code excluded. With random seed 21 and up to 900 candidate shots per stroke, the search found a two-stroke finish on each of the first three holes.

| Hole | Starting grid distance recorded by the search | Strokes found |
| --- | ---: | ---: |
| 1 | 235 cells | 2 |
| 2 | 234 cells | 2 |
| 3 | 157 cells | 2 |

The distance count includes the cup cell. Each result establishes that one feasible sequence exists in this model. It says little about difficulty for a player. A failed search would also be inconclusive because the sample budget is finite. Device tracking, rendering performance and touch controls need separate playtests.

The game source and artwork remain private.

[Back to the engineering portfolio](https://github.com/robs46859-eng)
