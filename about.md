---
layout: home
title: About
---

Common sense dictates that the faster you go over a speed bump, the more you destroy your suspension and break your neck on the roof of your car. Math says something different. A common forced mass-spring-damper ODE decreases in amplitude as the forcing increases in frequency; when that principle is applied to a quarter car model, I hypothesized that the same principle of increased frequency would hold true for increased speed. Proved correct by real life testing (not by me!) and preliminary models, I validated that initial assumption and provided additional analysis on the scope of the deflection reduction effect.

This project, made for Olin College's QEA3 final, is a MATLAB script that allows you to find the 'bounce' of your car going over a customized speed bump at a set speed. Utilizing a state-space simulator in MATLAB, one very reckless YouTuber, and many, many car specing websites, I created and validated a model that calculates the speed at which your car's suspension deflection while going over a speed bump is reduced by 10% from peak responsive deflection.

The variables at the top of the script are customizable and can be fitted to any car with linear, non-active suspension. The exact deflection is not tested to be accurate, but the deflection reduction is reasonably accurate to observation. Happy driving!


