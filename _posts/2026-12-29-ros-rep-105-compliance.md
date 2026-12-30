---
layout: post
title: Making Slam ROS REP Compliance
date: 2026-12-30 11:40:16
description: What the title says
mermaid:
  enabled: true
  zoomable: false
---

Not gonna rehash rep [105](https://www.ros.org/reps/rep-0105.html) and [103](https://www.ros.org/reps/rep-0103.html) so have a read of them before reading this article.

### Wait, so why am I doing this?

As per the requirements that I've set out in [here](https://rintaru.github.io/blog/2026/custom-slam-initial-scoping/), I want to be able to compare my slam-from-scratch's performance against other slam algorithms. The easiest way to test this is to feed global path planning algorithms outputs from mine and other slam algorithms and see how those path planners react. That brings us to this current article. Inorder to get my slam-from-scratch algorithm to talk to other path planners, it needs to be compliant with ROS Rep 105 and 103.
