## Navigation Algorithms

Bug algorithms are sensor-based motion planning
algorithms that enable a mobile robot to navigate
from a start position to a goal position in an
environment with unknown obstacles.

### Bug 0

- Moves directly toward the goal.
- Follows the obstacle boundary when an obstacle
  is encountered.
- Leaves the boundary when it can move toward
  the goal again.
- Does not require memory or distance-to-goal
  information.
- Does not guarantee reaching the goal even
  when a valid path exists.

### Bug 1

- Moves directly toward the goal until encountering
  an obstacle at the hit point.
- Traverses the entire obstacle boundary.
- Identifies the boundary point closest to the
  goal as the leave point.
- Returns to the leave point and resumes
  movement toward the goal.
- Requires memory to store navigation information.

### Algorithm Comparison

| Feature | Bug 0 | Bug 1 |
|---|---|---|
| Memory | Not required | Required |
| Distance to Goal | Not used | Used |
| Boundary Traversal | Partial | Full |
| Leave Point | Based on goal direction | Closest boundary point to goal |
| Path Finding | Not guaranteed | Guaranteed under theoretical assumptions |
| Shortest Path | Not guaranteed | Not guaranteed |
