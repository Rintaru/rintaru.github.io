---
layout: post
title: Building SLAM From Scratch
date: 2026-12-28 16:40:16
description: first post about slam-from-scratch
tags: custom_slam_project
mermaid:
  enabled: true
  zoomable: false
---

So I've got this cool new robot dog from Hiwonder and now I need to justify the $1000 purchase by building something cool with it.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/Murt_The_Dog.jpg" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Ok, just gotta give him a name now...
</div>

So the first thing I'm going to be working on is a slam-from-scratch project, cos' I wanted to work on something that contained a lot of math. Plus SLAM specifically, relies a lot on optimizers which is a powerful technique with a lot of applications.
Also in theory, I shouldn't have to address any of the hardware shortcomings of me dog so I can focus on writing software.

### A Macro level plan

Ok, so it turns out I should have a <a href="https://medium.com/@woodywu/game-knowledge-defining-macro-and-micro-329ca421c8f4">macro</a> level plan instead of just messing around with code immediately. So drawing inspiration from the tons of <a href="https://youtu.be/EVqGEtPj0M0?si=3dzrXCcxbqB7JOKu&t=397">Perun</a>'s content that i've consumed, here's what that's gonna look like:

```mermaid
graph TB;
   id1[Purpose/Landscape]--determines-->id2[Requirements];
   id2--determines-->id3[Design decisions];
   id3--determines-->id4[Implementation milestones]
```

#### Purpose/Landscape:

The purpose of this slam-from-scratch project, is to teach me math-heavy concepts like optimizers and mapping. The metric for success will be a comparison of my slam-from-scratch algorithm's performance against gmapping and cartographer.

Additionally I'll be evaluating usefulness for autonomous navigation, this will probably mean lining up with <a href="https://www.ros.org/reps/rep-0105.html">ROS Rep 105</a>.
Additionally, I want this project to be a platform for me to learn some complicated algorithms that I can go and use elsewhere.

For the time being, the only hardware that I have available is a hiwonder robot dog with a 2D lidar mounted on top. One curve ball that I've had to deal with, is that this robot has been bundled with an old <i>old</i> 2019 Jetson nano, and it's running ROS 1 and ubuntu 18.04!

I cannot escape the feeling that writing software for old hardware on an old OS would be a waste of time, so I'll have to think about making my slam algorithm portable in some way.

One other thing I'll have to deal with, is that a walking dog is a less than stable platform for a 2D lidar that needs to produce a navigable map, so I'll need to think about how I may compensate for orientation disturbances. I think in hindsight, I should have gone for a project that's more suited to my platform.

#### Requirements:

- Data processing pipeline to generate performance comparisons against other slam algorithms
- <a href="https://www.ros.org/reps/rep-0105.html">ROS Rep 105</a> compliant
- SLAM algorithm should be portable (in particular, it shouldn't be dependent on ROS 1)
- Orientation disturbance tolerant

In addition to these requirements, I'm gonna add a couple more:

- Process 2D Lidar with the possibility of extending to 3D points

The processing pipeline is to help me gauge how well me code runs. I'm stipulating 3D point processing beccause I want to maximize use cases for my SLAM algorithm in the future.

#### Design decisions:

- Use <a href="https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/45466.pdf">Google Cartographer</a> as a baseline and write my own optimizer.
- SLAM algorithm will be written as a library independent from ROS (perhaps as a header only library)
- Supported build environments should be ubuntu 24.04 x86(my laptop) and ubuntu 18.04 ARM(robot dog)

#### Implementation milestones:

1. Build environment setup
2. Static Mapping with stationary robot
3. Localization and Mapping at slow speed on laptop
4. Localization and Mapping at slow speed on robot dog
5. Unit testing
6. Bench marking pipeline to compare against other algorithms
7. Optimization and refactor
8. 3D Processing in unit test
