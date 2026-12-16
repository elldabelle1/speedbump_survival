---
title: Modeling
---

# Modeling & Simulation

My model focuses on the change in deflection as a response to changes in car speed and speed bump height. I used a state space simulation of ODEs representing my system in response to a function that encodes speed and speed bump height to create a script that solves the speed at which suspension deflection is reduced by 30%. My model of the tire-suspension system is a quarter car model, commonly used to analyse car suspension systems.

## Assumptions

The quarter car model assumes that all suspension and mass is uniform. This is not true in real life- mass is distributed unevenly across the car and the front and back suspension have different orientation and design. It also assumes that the strut (spring and damper assembly) is vertical and directly attached to the wheel. These assumptions are still reasonable because the exact displacement of the car is less important to my model than how the deflection response changes with speed.

The extrapolation of the model assumes that the inputted strut designs are transferable via the spring response and the vehicle does not use active suspension (computerized suspension response to strut deflection for a smoother ride). This means that this model is unreasonably inaccurate on models of car that have non-linear deflection response, and should only be used for cars that have non-adjusting

While writing this model, I vaugely followed a [MacPherson](https://carbuzz.com/mechanics-of-macpherson-struts-design-principles-driving-comfort/) 'strut' assembly, where the damper (shock absorber) and spring are combined into a single assembly.

## Derivation

### Model & Governing Equations

### State Space Matrices

To simulate the system, I encoded the states and outputs of the system in standard state space representation of form:

$$ \dot{x} = Ax + Bu \newline y = Cx + Du $$

Where A is the state matrix encoding all variables which store energy, B is the input matrix that scales the input function u ($$ F(t) $$), C encodes which outputs we want to take, and D is the feed-forward matrix. In my case, feed-forward was not included, so D is a matrix of zeroes.

A standard forced mass spring damper system has a governing equation of:

$$ \ddot{x} = \frac{F(t)}{m} - \frac{c}{m} \dot{x} - \frac{k}{m}x $$ 

And a state equation of:

$$ \dot{x} = \begin{pmatrix} \dot{x} \newline \ddot{x} \end{pmatrix} = 
\begin{pmatrix} 0 & 1 \newline -\frac{k}{m} & -\frac{c}{m} \end{pmatrix} \begin{pmatrix} {x} \newline \dot{x} \end{pmatrix} +  \begin{pmatrix} 0 \newline \frac{1}{m} \end{pmatrix}$$



## Simulation

## Verification and Validation

### Verification

(parameter sweeps)

### Validation


In the interest of not breaking traffic laws, I neglected to use my own car for validation. I instead had to settle for watching someone else break traffic laws. An automotive channel on YouTube called @Warped, takes slow-motion videos in which he goes over different kinds of speed bumps at slower and faster speeds in a beat-up car; to roughly validate the results of my model, I found the model of the car that he uses in his videos, estimated the masses and spring constants of his car, tires, and suspension, and plugged the specs into my own model.
