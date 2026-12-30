---
layout: post
title: Slam ROS REP Compliance as well as publishing pose data
date: 2026-11-30 11:40:16
description: What the title says
mermaid:
  enabled: true
  zoomable: false
images:
  slider: true
---

Not gonna rehash rep [105](https://www.ros.org/reps/rep-0105.html) and [103](https://www.ros.org/reps/rep-0103.html) so have a read of them before reading this article.

### Wait, so why am I doing this?

As per the requirements that I've set out in [here](https://rintaru.github.io/blog/2026/custom-slam-initial-scoping/), I want to be able to compare my slam-from-scratch's performance against other slam algorithms. The easiest way to test this is to feed global path planning algorithms outputs from mine and other slam algorithms and see how those path planners react. That brings us to this current article. Inorder to get my slam-from-scratch algorithm to talk to other path planners, it needs to be compliant with ROS Rep 105 and 103.

Currently, the Rviz view of slam-from-scratch is a lie. Rviz is able to align raw LIDAR to the published map cos' the robot is not moving and maps are published with the hardcoded assumption that the robot is not moving. Breaking away from this hardcoded assumption is gonna require a bunch of work, but the 1st step is to start publishing pose estimates and also involves compliance to ROS Rep 105 and 103.

### The Details:

Ok so what does this actually entail? Removing any hard coded assumptions, this is what the Rviz view looks like:

<swiper-container
    slides-per-view="1"
    navigation="true"
    pagination="true"
    pagination-clickable="true"
    effect="fade"
    loop="false"
    fade-effect-cross-fade="true">

    <swiper-slide>
        {% include figure.liquid path="assets/img/Screenshot_from_2026-12-30_18-37-46.png" class="img-fluid rounded" %}
        <div class="caption">Fig1 Legend:
            <span style="color:red">Red:Unknown map grid point</span>,
            <span style="color:grey">Black: Obstacle map grid point</span>,
            <span style="color:white">White: Free map grid point</span>,
            <span style="color:green">Raw LIDAR</span></div>
    </swiper-slide>

    <swiper-slide>
        {% include figure.liquid path="assets/img/Screenshot_from_2026-12-30_18-37-46_frames_of_reference.png" class="img-fluid rounded" %}
        <div class="caption">Fig2 Frames of reference:
            <span style="color:red">Map grid frame of reference</span>,
            <span style="color:green">Lidar frame of reference</span></div>
    </swiper-slide>

</swiper-container>

There are two reasons for why the Rviz view looks like this: Firstly, in ROS REP 103, LIDAR frames of reference treat right direction(x+) as forwards, whereas map frames of reference treat north(y+) as forwards. Secondly, there is nothing that is publishing the pose of LIDAR's origin relative to the map origin.
