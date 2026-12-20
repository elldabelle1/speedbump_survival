---
title: Modeling
layout: page
math: true
---

# Modeling & Simulation

My model focuses on the change in deflection as a response to changes in car speed and speed bump height. I used a state space simulation of ODEs representing my system in response to a function that encodes speed and speed bump height to create a script that solves the speed at which suspension deflection is reduced by 30%. My model of the tire-suspension system is a quarter car model, commonly used to analyse car suspension systems.

## Assumptions

The quarter car model assumes that all suspension and mass is uniform. This is not true in real life- mass is distributed unevenly across the car and the front and back suspension have different orientation and design. It also assumes that the strut (spring and damper assembly) is vertical and directly attached to the wheel. These assumptions are still reasonable because the exact displacement of the car is less important to my model than how the deflection response changes with speed.

The extrapolation of the model assumes that the inputted strut designs are transferable via the spring response and the vehicle does not use active suspension (computerized suspension response to strut deflection for a smoother ride). This means that this model is unreasonably inaccurate on models of car that have non-linear deflection response, and should only be used for cars that have non-adjusting

While writing this model, I vaugely assumed a [MacPherson](https://carbuzz.com/mechanics-of-macpherson-struts-design-principles-driving-comfort/) 'strut' assembly, where the damper (shock absorber) and spring are combined into a single assembly.

## Derivation

### Model & Governing Equations

![Full quarter car nodel diagram](https://github.com/elldabelle1/speedbump_survival/blob/7141c4706d0fd2abac6983938def34c64f48b6e4/system_diagramqea3final.png)

### State Space Matrices

To simulate the system, I encoded the states and outputs of the system in standard state space representation of form:

$$ \dot{x} = Ax + Bu$$
$$ y = Cx + Du $$

Where A is the state matrix encoding all variables which store energy, B is the input matrix that scales the input function u (F(t)), C encodes which outputs we want to take, and D is the feed-forward matrix. In my case, feed-forward was not included, so D is a matrix of zeroes.

A standard forced mass spring damper system has a governing equation of:

$$ \ddot{x} = \frac{F(t)}{m} - \frac{c}{m} \dot{x} - \frac{k}{m}x $$ 

And a state equation of:

$$ \dot{x} = \begin{pmatrix} \dot{x} \newline \ddot{x} \end{pmatrix} = 
\begin{pmatrix} 0 & 1 \newline -\frac{k}{m} & -\frac{c}{m} \end{pmatrix} \begin{pmatrix} {x} \newline \dot{x} \end{pmatrix} +  \begin{pmatrix} 0 \newline \frac{1}{m} \end{pmatrix}$$

Our coupled mass spring damper has the same form, but instead of scalar values, we can represent m, k, and c as matrices (derived from the expanded governing equations).

$$ M =  \begin{pmatrix} m_s & 0 \newline 0 & m_u \end{pmatrix} $$
$$ K =  \begin{pmatrix} -k_s \hspace(1cm) & k_s \newline k_s -(k_s + k_t) \end{pmatrix} $$
$$ C  = \begin{pmatrix} -c_s \hspace(1cm) & c_s \newline c_s -(c_s + c_t) \end{pmatrix} $$

Our state vector expands to include all 4 states:

$$ z(t) =  \begin{pmatrix} x_s \newline x_u \newline \dot{x_s} \newline \dot(x_u) \end{pmatrix}$$

From the state matrices we can define system matrix A as:

$$ A = \begin{pmatrix} 0 & 1 \newline -\frac{K}{M} & -\frac{C}{M} \end{pmatrix} $$

The B matrix is a combination of my disturbance matrix, d:

$$ d = \begin{pmatrix} 0 \newline k_t \end{pmatrix} $$

Accounting for the unmeasured disturbance to the output caused by k_t, and the base output matrix:

$$ \begin{pmatrix} 0 \newline \frac{1}{m} \end{pmatrix}$$

The dimensions are padded out with 4 zeroes at the top and two ones on the left side of the bottom half to give us:

$$ B =  \begin{pmatrix} 0 & 0 \newline 0 & 0 \newline 1 & 0 \newline 1 & M \backslash d \end{pmatrix}$$

Padded, this matrix is of proper size to add with the product produced by matrix A.

Output matrix C needs to collect the displacements of both masses (velocity is not important for this application) while encoding their opposition to each other, therefore:

$$ C =  \begin{pmatrix} 1 & -1 & 0 & 0 \end{pmatrix} $$

This system does not include feed-forward, so the feed-forward matrix D = 0.

## Simulation

## Verification and Validation

### Verification

(parameter sweeps)

### Validation


In the interest of not breaking traffic laws, I neglected to use my own car for validation. I instead had to settle for watching someone else break traffic laws. An automotive channel on YouTube called @Warped, takes slow-motion videos in which he goes over different kinds of speed bumps at slower and faster speeds in a beat-up car; to roughly validate the results of my model, I found the model of the car that he uses in his videos, estimated the masses and spring constants of his car, tires, and suspension, and plugged the specs into my own model.
