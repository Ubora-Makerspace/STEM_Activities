# Line Following using PID control

 We started by making the robot follow a line using plain logic. This document explains what we did there, why it runs into limits, and how PID control fixes those limits. At the end we put it all into pseudocode you can build in blocks.


## What we did with logic

The quad RGB sensor has four probes under the robot. Each one either sees the line or doesn't, so the sensor gives us a pattern like 0110, where 1 means "I see the line".

We used those patterns to decide what to do:

- `0110`: the line is under the middle two probes, so drive straight.
- `0100 or 0010`: the line has slipped toward one side, so turn a little to bring it back.
- `1000 or 0001`: the line is at the far edge, so turn hard.

In pseudocode it looked something like this:

```python
forever
    if pattern is 0110
        go straight
    if pattern is 0100
        turn left a little
    if pattern is 0010
        turn right a little
    if pattern is 1000
        turn left a lot
    if pattern is 0001
        turn right a lot
```
![line follower](./images/line-f.png)

This work for slow speeds on a simple track.

But if you run it for a while you notice a few things. The robot moves in jerks, because it only knows a handful of situations and snaps from one response to the next. Between two patterns, the robot has no idea whether it is a little off or a lot off. And when you speed it up, it starts to zigzag and eventually loses the line, since the same fixed turn is either too much for small errors or too little for big ones.

The problem is that our rules only answer "which zone is the line in?" They don't answer "how far off am I, and what is happening to that?"


## The idea behind control theory

Control theory is the study of this exact problem: you have something you want to hold at a target value, you can measure how far it is from the target, and you can push on it. How should you push?

Terminologies:

The **setpoint** is what we want. For us, the line sits exactly in the center of the sensor.

The **measurement** is what the sensor tells us. We get a number from the sensor called deviation, from -100 to 100. Zero means the line is centered. A negative number means it has drifted one way and a positive number means it has drifted the other way. The further from zero, the further off we are.

The **error** is the difference between what we want and what we measure. Since our target is zero, the error is simply the deviation.

The **correction** is how much we change the motors in response. The whole goal is to pick a correction that brings the error back to zero and keeps it there.

This loop of measure, compare, correct, measure again is called feedback. It is what makes the robot able to cope with a low battery, a slippery floor, or one wheel that is a bit weaker than the other. Without feedback we would just be guessing how long to run the motors.

## 1. The big idea: feedback control

**Open loop:** "Run the motors at 30% for 5 seconds." Nothing is measured, so battery level, floor friction or a bump will ruin the result.

**Closed loop (feedback):** Measure what is really happening, compare it to what we want, and adjust. PID is one way of deciding *how* to adjust.

```
Setpoint ──► (+/−) ──► Controller ──► Motors ──► Robot ──┬──► Position on line
  (0)          ▲         (PID)                           │
               │                                         │
               └────────── Sensor (deviation) ◄──────────┘
```

The whole goal: **make the error go to zero and stay there.**

PID is the way of choosing the right correction. It looks at the error in three ways, and each one is multiplied by a number called a gain: Kp, Ki and Kd.


## P: react to how far off you are

The P term looks at the error right now. The correction is proportional to it, which just means that twice the error gives twice the correction.

```
`Kp` is the constant of proportionality
correction = Kp * error
```

Think of the robot drifting to one side. If it is only slightly off, it makes a gentle turn. If it is far off, it turns sharply. That is the improvement over our pattern logic: instead of a few steps, the response grows smoothly with the error.

Kp decides how strongly the robot reacts. If Kp is too small, the robot is lazy and leaves the line on curves. If it is too big, it over-corrects, swings past the line, corrects back too hard, and wobbles from side to side. Somewhere in between is a Kp where it follows nicely.

This is exactly what the first program in the screenshot does. It uses Kp only:

```
left_power  = base_power - kp * deviation
right_power = -1 * (base_power + kp * deviation)
```

The base power is the normal driving speed. The correction is taken from one wheel and added to the other, and that difference between the wheels is what steers the robot. The -1 on the right motor is just because the two motors face opposite directions, so one has to spin backwards for the robot to go forward. It has nothing to do with the control idea.


## D: react to how fast the error is changing

P has a blind spot. It only knows where the robot is, not where it is going.

Picture the robot swinging back toward the center quickly. The error is getting smaller, so P is easing off, but the robot has momentum and is going to shoot past the line. P cannot see that coming, so we get the wobble.

The D term looks at the change in the error. How fast is it shrinking or growing?

```cpp
change = error now - error a moment ago
correction = Kd * change
```

If the error is shrinking fast, D pushes against the motion, like a gentle brake. It says "you are getting close quickly, ease off now so you don't overshoot". If the error is growing fast, D adds extra correction early, before things get bad.

The easiest way to picture it is running toward a wall and wanting to stop right at it. P is how hard you run based on distance. D is you noticing how fast the wall is approaching and slowing down in time.

If Kd is too high, the motors get twitchy, because D reacts to every little jump in the sensor reading, including noise.


## I: react to how long the error has lasted

Sometimes a robot is only a little off, but it stays a little off. Maybe one motor is slightly weaker, so the robot always rides a bit to the left of the line.

P sees a small error and makes a small correction. If that correction is balanced by the drift, the robot settles in a place that is close to the line but not on it. The error is not zero, but it also isn't getting any bigger, so P has nothing more to say.

The I term fixes this by remembering. Every loop, it adds the current error to a running total.

```cpp
total = total + error
correction = Ki * total
```

If the error stays at +5 for a long time, the total keeps climbing, so the correction keeps growing, until the robot is pushed back to the center. Once the error reaches zero, the total stops growing and holds the value that cancels out the drift.

The risk with I is that it keeps adding even when nothing can be fixed. If you pick the robot up off the line, the error stays large, the total grows huge, and when you put the robot back down it lurches. This is called windup, and the fix is to put a limit on how large the total is allowed to get.

I is slow and is the least often needed. Many good line followers run perfectly well on P and D alone.


## Putting it together

The three parts add up into one correction:

```cpp
correction = Kp * error + Ki * total + Kd * change
```

A way to remember it:

- P is the present: how far off am I?
- D is the future: where am I heading?
- I is the past: how long have I been off?

Compared with our pattern logic, this gives the robot a continuous sense of how far off it is, a sense of direction, and a memory. Instead of picking one of five responses, it computes the right-sized one every time. That is why PID keeps its smoothness as you raise the speed, while the logic version starts to jerk.

The technical name for the thing we are doing, if you want to look it up, is a PID controller. In the formal version it uses real calculus: the integral of the error over time for I, and the derivative of the error for D. Our robot loop runs in small steps, so the integral becomes a running sum and the derivative becomes "this reading minus the last one". It is the same idea, just simpler to write.


## Building it in pseudocode

We grow the program in stages. Each stage adds one letter. Build them in order and run each one before moving on, so teachers can see what every part contributes.

### Stage 1: P only

This is the program from the screenshot, written with a variable for the error and one for the correction so that the next stages slot in easily.

```python
set base_power to 30
set kp to 0.8

forever
    set error to sensor deviation
    set correction to kp * error

    set left_power to base_power - correction
    set right_power to -1 * (base_power + correction)

    drive motors with left_power and right_power
    wait 0.01 seconds
```

Try changing kp to 0.1, then 0.8, then 3 and watch what happens. You should see it go lazy, then smooth, then wobbly.

![line-follower with proportional gain correction](./images/pid.png)

**The differential and integral correction require understanding the mathematics involved in the actual control so this is optional**

### Stage 2: add D

Create two new variables, last_error and derivative. We keep the last error so we can compare it with the current one.

```python
set base_power to 30
set kp to 0.8
set kd to 0.5
set last_error to 0

forever
    set error to sensor deviation
    set derivative to error - last_error
    set correction to kp * error + kd * derivative
    set last_error to error

    set left_power to base_power - correction
    set right_power to -1 * (base_power + correction)

    drive motors with left_power and right_power
    wait 0.01 seconds
```

The order matters here. Work out the derivative first, and only then update last_error. If you swap them, the derivative is always zero.

The wait at the end is there so every loop takes roughly the same amount of time. The derivative and the total both assume that.

To test this one, raise kp until the robot starts to wobble, then slowly raise kd. The wobble should calm down.

### Stage 3: add I

Create two more variables, total and ki. We also limit the total so it can't wind up.

```python
set base_power to 30
set kp to 0.8
set ki to 0.01
set kd to 0.5
set total to 0
set last_error to 0

forever
    set error to sensor deviation

    set total to total + error
    if total > 100
        set total to 100
    if total < -100
        set total to -100

    set derivative to error - last_error
    set correction to kp * error + ki * total + kd * derivative
    set last_error to error

    set left_power to base_power - correction
    set right_power to -1 * (base_power + correction)

    drive motors with left_power and right_power
    wait 0.01 seconds
```

Keep ki small. Start at zero and only add some if the robot clearly sits to one side of the line.

The button A stop script and the sensor-printing script from the screenshot stay exactly as they are. Keep the printing in its own script, away from the control loop, because slow print blocks inside the loop would change the timing.



## Tuning

Nobody gets the numbers right on the first try, and that is normal. A method that works well in a classroom:

1. Set ki and kd to zero. Raise kp until the robot follows the line but starts to wobble, then back it off a little.
2. Raise kd slowly until the wobble goes away.
3. Only if the robot always sits to one side, add a very small ki.

A few things you will see, and what to do about them:

- The robot is lazy and leaves the line on curves: raise kp.
- It wobbles from side to side: lower kp or raise kd.
- The motors sound twitchy: lower kd.
- It sits slightly to one side on straights: add a tiny ki.
- It runs away from the line instead of toward it: the sign is wrong, so swap the plus and minus in the power blocks.

The best numbers depend on the speed. If you raise base_power, expect to lower kp or raise kd.