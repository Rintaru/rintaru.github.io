---
layout: post
title: Custom Slam Initial Scoping out
date: 2015-03-15 16:40:16
description: first post about custom slam
tags: custom_slam_project
---

So I've got this cool new robot dog from Hiwonder and now I need to justify the $1000 purchase by doing some work on it.

So the first thing I'm going to be working on is a slam-from-scratch project, cos' I wanted to work on something that contained a lot of math. Plus SLAM specifically, relies a lot on optimizers which is a powerful technique with a lot of applications.
Also in theory, I shouldn't have to address any of the hardware shortcomings of me dog so I can focus on writing software.

### Macro Process<sup>(tm)</sup>

Having consumed a lot of <a href="https://www.youtube.com/@PerunAU">Perun</a>'s content. Here's what the planning process is gonna look like:
 1. Determine high level requirements
 2. Architectural decisions
 3. Initial Implementation outline

### Requirements:

- Use <a href="https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/45466.pdf">Google Cartographer</a> as a baseline
- Supported build environments should be ubuntu 24.04 and ubuntu 18.04
- Supported hardware is x86 and ARM
- Process 2D Lidar with the possibility of extending to 3D points
