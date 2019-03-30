This index contains a list of all available and default modules. A short description and mention of particular properties/parameters should render an overview and allow for convenient creation of new planners. For implementation details and full list of parameters see source code.

**Module Indices by Type**
* [Trajectory Generators](#Trajectory_Generators)
  * [Segment Selectors](#Segment_Selectors)
  * [Generator Updaters](#Generator_Updaters)
* [Trajectory Evaluators](#Trajectory_Evaluators)
  * [Cost Computers](#Cost_Computers)
  * [Value Computers](#Value_Computers)
  * [Next Selectors](#Next_Selectors)
  * [Evaluator Updaters](#Evaluator_Updaters)
  * [Sensor Models](#Sensor_Models)
* [Back Trackers](#Back_Trackers)

## Trajectory Generators
| Module | Description |
| --- | --- |
| Uniform | Expand selected segments with local motion primitives by uniformly sampling the control space, i.e. yaw-rate, ascent/descent angles. |
| RandomLinear | Expand selected segments by sampling linear trajectories. Can sample yaws, planar or spherical. |
| MavTrajectoryGeneration | Utilizes the [mav_trajectory_generation](https://github.com/ethz-asl/mav_trajectory_generation) library to create smooth polynomial trajectories. Currently mostly proof of concept, samples random target points as goal selection. |
| RRT | Extend the trajectory tree by randomly sampling the allowed space and connecting to the closest existing segment. Can crop partially infeasible trajectories to encourage exploration of boundaries. |
| RRTStar | Based on the RRT generator. Furthermore allows attaching new segments to nearby highest value segments instead of closest ones, rewiring of existing trajectories to increase their value and rewiring of children of the root segment when they are not selected to keep their respective branches alive. |

## Segment Selectors
| Module | Description |
| --- | --- |
| GreedySelector | Selects the segment with the highest value in the trajectory tree. Can discriminate between the full tree and leaves only. |
| RandomWeighted | Select segments at random, weighted with their values. The probability of a segment being selected is computed as `P(x) = 1/Z value(x)^factor` . Can add extra probability for leaves, uniform probabilities to guarantee non-zero probability for all segments and exclude already expanded segments. |

## Generator Updaters
| Module | Description |
| --- | --- |
| GeneratorUpdateNothing | Default generator updater. Does not perform further actions. |
| GeneratorResetTree | Discard all current segments and start building the trajectory tree from scratch. |
| RecheckCollision | Remove all trajectory segments that are no longer collision free. |

## Trajectory Evaluators
| Module | Description |
| --- | --- |
| NaiveEvaluator | Counts the number of unknown voxels visible by a simulated sensor model. |

## Cost Computers
| Module | Description |
| --- | --- |
|  | |

## Value Computers
| Module | Description |
| --- | --- |
|  | |

## Next Selectors
| Module | Description |
| --- | --- |
|  | |

## Evaluator Updaters
| Module | Description |
| --- | --- |
|  | |

## Sensor Models
| Module | Description |
| --- | --- |
|  | |

## Back Trackers
| Module | Description |
| --- | --- |
|  | |

# Planner Node


# Experiment Nodes