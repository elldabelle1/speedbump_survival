---
title: Modeling
layout: page
mathjax: true
---

# Modeling & Simulation

My model focuses on the change in deflection as a response to changes in car speed and speed bump height. I used a state space simulation of ODEs representing my system in response to a function that encodes speed and speed bump height to create a script that solves the speed at which suspension deflection is reduced by 30%. My model of the tire-suspension system is a quarter car model, commonly used to analyse car suspension systems.

## Assumptions

The quarter car model assumes that all suspension and mass is uniform. This is not true in real life- mass is distributed unevenly across the car and the front and back suspension have different orientation and design. It also assumes that the strut (spring and damper assembly) is vertical and directly attached to the wheel. These assumptions are still reasonable because the exact displacement of the car is less important to my model than how the deflection response changes with speed.

The extrapolation of the model assumes that the inputted strut designs are transferable via the spring response and the vehicle does not use active suspension (computerized suspension response to strut deflection for a smoother ride). This means that this model is unreasonably inaccurate on models of car that have non-linear deflection response, and should only be used for cars that have non-adjusting

While writing this model, I vaugely assumed a [MacPherson](https://carbuzz.com/mechanics-of-macpherson-struts-design-principles-driving-comfort/) 'strut' assembly, where the damper (shock absorber) and spring are combined into a single assembly.

## Derivation

### Model & Governing Equations

![Full quarter car model diagram](system_diagramqea3final.png)

To derive my governing equations, I broke the wheel suspension assembly down into two coupled mass-spring-dampers. The tire assembly mass-spring-damper, with the spring and damper representing the elastic reaction of the tire tread, is forced by the speed bump, represented by a sinusoidal impulse y(t). The suspension mass-spring-damper, with the spring and damper representing the 'shock' illustrated in the MacPherson example, responds to the motion of the tire mass-spring-damper relative to the road.

![Full quarter car free body diagram](quarter_car_freebody.png)

After creating a free body diagram of the system forces, I used Newton's Second Law (F = ma) to arrange the forces on the sprung mass (the car) and the unsprung mass (the tire) into two coupled second order ODEs.

$$ m_s\ddot{x}_s = -k_s(x_s - x_t) - c_s(\dot{x}_s - \dot{x}_t) $$
$$ m_u\ddot{x}_t = -k_t(x_t - y(t)) - c_t(\dot{x}_s - \dot{y}(t)) - (-k_s(x_s - x_t) - c_s(\dot{x}_s - \dot{x}_t)) $$ 

The forces are derived from equations for the known component forces- spring force and damping force are spring constant times displacement and damping constant times velocity difference respectively. The spring and damping force for the unsprung mass are based on the motion and position of y(t), while the spring and damping force of the sprung mass are based on the motion and position of the unsprung mass. Self-weight and resting length of the springs and masses can be neglected because they could potentially be replaced by an offset to the function's raw output. 

The forces of the sprung weight affect the unsprung weight and not vice versa because the tire spring does not directly act on the sprung mass, while the suspension spring does directly act on the unsprung mass. Despite not being an encoded parameter, the motion of the tire affects the motion of the suspension through the coupling in the displacement terms of the damping and spring forces.

The speed bump is encoded a sine wave of the form:

$$ y(t) = Asin( \omega t) $$

Where omega represents the angular velocity. For the purposes of my model (focused on accuracy of changes in deflection as speed is added or subtracted), I choice represent the angular velocity as the angular velocity of the wheel (derived from the linear velocity of the car) and A as the height of the speed bump.

The angular velocity is two times pi times the rotational speed, or rotational frequency. The rotational frequency is the linear speed divided by half a revolution times the wheel diameter.

$$ f = \frac{v}{\pi d} $$
$$ \omega = 2 \pi (\frac{v}{\pi d}) $$

In simulation, the disturbance y(t) is cut off to zero on either side of a single pulse of this function, creating an impulse for the state space simulation of my governing equations to respond to.

In order to better understand my governing equations, I plotted them in the phase plane. First, I converted them to a system of four first order ODEs:

$$ \dot{x}_s = v_s $$
$$ \dot{v}_s = \frac{1}{m_s}(-k_sx_s + k_sx_t - c_s\dot{x}_s + c_s\dot{x}_t $$

$$ \dot{x}_t = v_t $$
$$ \dot{v}_t = \frac{1}{m_t}(-k_tx_t + k_ty(t) - c_t\dot{x}_t + c_t\dot{y}(t)) $$

$$ \dot{x}_s = v_s $$
$$ \dot{x}_t = v_t $$
$$ \dot{v}_s = \frac{1}{m_s}(-k_sx_s + k_sx_t - c_sv_s + c_sv_t$$
$$ \dot{v}_t = \frac{1}{m_t}(-k_tx_t + k_ty(t) - c_tv_t + c_t\dot{y}(t)) $$

Plotted in MATLAB, the phase portaits of the individual masses look like this:

![phase plots](phase_plots.jpg)

Both are a variation on a stable spiral, decaying smaller and smaller over time. The coupling causes initial jaggedness as the masses affect one another's motion, but that jaggedness smooths out over time as the system motion decays.

### State Space Matrices

To simulate the system, I encoded the states and outputs of the system in standard state space representation of form:

$$ \dot{x} = Ax + Bu$$
$$ y = Cx + Du $$

Where A is the state matrix encoding all variables which store energy, B is the input matrix that scales the input function F(t), C encodes which outputs we want to take, and D is the feed-forward matrix. In my case, feed-forward was not included, so D is a matrix of zeroes.

A standard forced mass spring damper system has a governing equation of:

$$ \ddot{x} = \frac{F(t)}{m} - \frac{c}{m} \dot{x} - \frac{k}{m}x $$ 

And a state equation of:

$$ \dot{x} = \begin{pmatrix} \dot{x} \newline \ddot{x} \end{pmatrix} = 
\begin{pmatrix} 0 & 1 \newline -\frac{k}{m} & -\frac{c}{m} \end{pmatrix} \begin{pmatrix} {x} \newline \dot{x} \end{pmatrix} +  \begin{pmatrix} 0 \newline \frac{1}{m} \end{pmatrix}$$

Our coupled mass spring damper has the same form, but instead of scalar values, we can represent m, k, and c as matrices (derived from the expanded governing equations).

$$ M =  \begin{pmatrix} m_s & 0 \newline 0 & m_u \end{pmatrix} $$
$$ K =  \begin{pmatrix} -k_s & k_s \newline k_s & -(k_s + k_t) \end{pmatrix} $$
$$ C  = \begin{pmatrix} -c_s & c_s \newline c_s & -(c_s + c_t) \end{pmatrix} $$

Our state vector expands to include all 4 states:

$$ z(t) =  \begin{pmatrix} x_s \newline x_u \newline \dot{x}_s \newline \dot{x}_u \end{pmatrix}$$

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

### Set-up & Parameters

In the interest of not breaking traffic laws, I neglected to use my own car for simulation validation. I instead had to settle for watching someone else break traffic laws. An automotive channel on YouTube called @Warped, takes slow-motion videos in which he goes over different kinds of speed bumps at slower and faster speeds in a beat-up car; to roughly validate the results of my model, I found the model of the car that he uses in his videos, estimated the masses and spring constants of his car, tires, and suspension, and plugged the specs into my own model. In his videos, I could see that his suspension deflection had significantly reduced at ~80mph, which I expected to hold true for my model. I used [this video](https://www.youtube.com/watch?v=1lV-2gGIYmw) as reference, specifically the chapter about "Testing suspension killers."

From the general brand of his car (Mercedez-Benz), the shape of the car, and a tire pressure guide briefly flashed in one of his videos, I pinpointed his model as a [2001 Mercedez-Benz E320](https://www.carspecs.us/cars/2001/mercedes-benz/e320/10228#make=mercedes-benz&year=2000-20260). This car does not have active suspension and is in possession of a linear suspension system, so my model by specs should work for it fine.

![E32P W210 suspension diagram](2001mercedesbenze320_frontsuspension.png)

This car has a curb weight of 3,823 lbs. The doors on his car have been removed, which subtracts [~27kg per door](https://usedparts.mercedes-benz.com/en/Part-type/Body-and-detachable-parts/Doors/Rear-right-door/Right-rear-door-oxid-464.html). This gives us a car weight of 1626kg, including all tire assemblies. The tires for a standard E320 are [215/55R16](https://www.wheel-size.com/size/mercedes/e-class/2001/#trim-br210-1996-2003-e-320--221-426), making them mid-sized sedan tires likely weighing in at [~11kg](https://www.apollotyres.com/en-in/stories/blogs/tyre-guides/how-much-does-a-tyre-weigh/). The standard E320 rims weigh [~10kg](https://forums.mercedesclub.org.uk/index.php?threads/weight-of-alloy-wheels.56448/), the standard sway bar weighs [~35lbs,](https://www.pelicanparts.com/More_Info/HR72724.htm?pn=HR-72724) (~16kg, divided between two tires 8kg), and the standard control arm weighs [~5kg](https://www.onlineautomotive.co.uk/mercedes-benz/e320/3.2l/steering-and-suspension/wishbones/nk/nk5013338), giving me a tire assembly of 34kg.

With the tire weights and overall weight, we can estimate our overall car mass without tire inclusion. The driver is a reasonably tall adult male of average weight, so I estimated he weighed around 90kg (added to our car mass)

$$ m_s = 1580kg$$
$$ m_t = 34kg $$

For the coil spring constant, I used the higher end of a generalized spring constant estimate for midsize sedans, putting it at [~45N/mm](https://www.bestsprings.cn/news/knowledge/spring-constant-of-a-car-suspension-definition-formula-and-selection.html) or ~45,000 N/m. For the tire stiffness I used the vertical stiffness of 215/45R16 (one size smaller than recommended size because more concrete numbers were available) pumped to 200kPa (I assumed a lower tire pressure based on the give visible in the video), [260949N/m](https://www.researchgate.net/publication/335380981_Robust_Optimization_of_Road_Vehicle_Suspension_Considering_the_Variation_of_Tire_Vertical_Stiffness/figures)

$$ k_s = 45000 \frac{N}{m}$$
$$ k_t = 260949 \frac{N}{m}$$

The 2001 Mercedez-Benx E320 W210 uses a double-wishbone (A-arm) front suspension, for which a typical front damping coefficient is [~1320.92N-s/m](https://www.google.com/url?sa=i&source=web&rct=j&url=https://www.ijcrt.org/papers/IJCRT2502631.pdf&ved=2ahUKEwjVlL-pruGYAxV5T0EAHdFWNCYQzM0VeggIAggBCBwQAg&opi=89978449&cd&psig=AOvVaw3VIY4N0tJBjZCVZ3tCpe10&ust=1797834706201000). The tire damping is found from the mass, spring constant, and damping ratio of the tire, with equation: 

$$ c_t = 2\zeta \sqrt{mk} $$

I used a tire damping constant of .02 due to [accuracy improvements](https://asmedigitalcollection.asme.org/dynamicsystems/article-abstract/113/1/134/394937/The-Influence-of-Tire-Damping-in-Quarter-Car?redirectedFrom=fulltext) in quarter car models.

This gives us damping coefficients of:

$$c_s = 1321 \frac{Ns}{m}$$
$$c_t = 67.7 \frac{Ns}{m}$$

Since @Warped is famously from Chicago and the chapter of his video I am focusing on involves him running over what appears to be a standard rubber residential speedbump, I found the [City of Chicago Speedbump Specifications](https://www.google.com/url?sa=i&source=web&rct=j&url=https://www.chicago.gov/content/dam/city/depts/dps/ContractAdministration/Specs/2013/Spec101202.pdf&ved=2ahUKEwjS5YzesuGYAxWJY0EAHcqqPbMQzM0VeggIAggBCBgQAg&opi=89978449&cd&psig=AOvVaw2FchBpxrpV3WhL3nl6En7C&ust=1797835890267000), which cap residential speed bump thickness at around 3in.

$$h = .0762m$$

### Computer Simulation

Using the listed parameter values, I first used my state-space model in MATLAB to generate three plots of the car's response to motion at differing speeds; one at 10mph, one at 60mph, and one at 120mph. In the 10mph graph, we see a behavior of the model which will become relevant in our parameter sweeps; the 'direct-following' phase of the car/speed bump interaction, since the deflection is measured relative to the ground, displays to a "higher response" than the quicker speeds.

![low speed deflection](deflection_v_bumplow.jpg)
![medium speed deflection](deflection_v_bumpmed.jpg)
![high speed deflection](deflection_v_bumphigh.jpg)

As expected, there is a gentle following with a slight overshoot at low speeds, a violent downwards deflection at medium speeds (this is what causes the bottoming out seen in the previously mentioned @Warped video at [2:08](https://www.youtube.com/watch?v=1lV-2gGIYmw)), and a lower downwards deflection at high speeds. 

I performed a sweep of the maximum suspension response (excluding following response, which appears to be larger due to the car being *technically* further from the ground, but is not as relevant because it does not cause subframe or suspension damage) and wrote a script to find at what speed the response decreases 10% from peak response. I used smoothdata() to mark the maximum response and 10% decrease because the original simulation data has jagged edges, potentially due to balancing and opposing wave behavior.

![speed parameter sweep](speed_v_response.jpg)

The ten percent reduction at ~90mph is reasonably close to the deflection reduction at 80mph observed in the video, validating the model roughly. Given more time, I would create a setup of my own with more accurately measured speeds, deflections, and car specifications.
