# rrt-motion-planner

RRT and RRT* implementations for 2D configuration space planning in C++17,
with real-time visualization and benchmark comparisons.

## Algorithms

- **RRT** (Rapidly-exploring Random Tree) — Baseline sampling-based planner
- **RRT*** — Asymptotically optimal variant with rewiring step

## Planned Features

- 2D C-space with configurable obstacle maps
- SFML visualizer rendering tree edges, sampled nodes, final path,
  and obstacles in real time
- Configurable parameters: step size, goal bias, max iterations,
  goal threshold
- Benchmark suite: nodes explored, path length, runtime, convergence rate
- CLI: `./rrt_planner --algo rrt_star --map map.txt --visualize`

## Stack

C++17, SFML, CMake

## Status

Starting September 2026, after
[cpp-convex-hull](https://github.com/mpraneel/cpp-convex-hull).
Part of a broader motion planning and robotics systems portfolio.

## Background

RRT and RRT* are the backbone of sampling-based motion planning used in
robot arms, autonomous vehicles, and humanoid locomotion. This implementation
focuses on understanding the core data structures and convergence behavior
from first principles before moving to full SLAM in
[lidar-slam-2d](https://github.com/mpraneel/lidar-slam-2d).
