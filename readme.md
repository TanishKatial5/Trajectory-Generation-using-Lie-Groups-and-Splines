# 🚀 Trajectory Planning using Lie Groups and Splines

This project focuses on **trajectory generation for drones in 3D space** using advanced mathematical concepts such as **Lie groups, Lie algebras, exponential and logarithmic mappings, and spline interpolation**. The work combines principles from **differential geometry, robotics, and motion planning** to produce **smooth, continuous, and dynamically feasible drone trajectories**.

---

## 📘 Table of Contents
1. [Introduction](#-introduction)
2. [Mathematical Background](#-mathematical-background)
3. [Project Overview](#-project-overview)
4. [Implementation Details](#️-implementation-details)
5. [Results](#-results)
6. [How to Run](#-how-to-run)
7. [Future Work](#-future-work)
8. [References](#-references)
9. [Authors](#-authors)
10. [License](#-license)

---

## 🧩 Introduction

Trajectory planning is a key component of **autonomous robotics**, enabling systems like drones to move smoothly between poses while satisfying geometric and dynamic constraints. Traditional Euclidean-space interpolations often fail to capture the **rotational continuity** and **nonlinear geometry** of 3D motion.

This project addresses that limitation by leveraging the mathematical structure of **Lie groups (SO(3), SE(3))**, enabling consistent interpolation of orientation and position.

---

## 📐 Mathematical Background

### Lie Groups & Lie Algebras
- **Lie Groups**: Continuous groups that represent smooth transformations, such as rotation (`SO(3)`) and rigid body motion (`SE(3)`).
- **Lie Algebra**: The tangent space at the identity of a Lie group, representing infinitesimal transformations.
- The mapping between the two is handled via:
  - **Exponential map (`exp`)** — maps from the Lie algebra to the Lie group.
  - **Logarithmic map (`log`)** — maps from the Lie group back to the Lie algebra.

### Exponential and Logarithmic Maps
These mappings allow us to:
- Move smoothly on curved manifolds.
- Interpolate rotations or poses directly on the group rather than in Euclidean space.

For example:
- In `SO(3)`, the exponential map uses **Rodrigues' formula**.
- In `SE(3)`, it involves a combination of translation and rotation components.

### Spline Interpolation on Manifolds
- Classical splines operate in Euclidean space.
- Here, we generalize splines to **manifold-valued data** (e.g., orientations on SO(3)).
- Using the `log` and `exp` maps, we perform interpolation in the tangent space, ensuring group consistency and smoothness.

---

## 🎯 Project Overview

### Objective
To develop a **trajectory generation framework** that can:
1. Represent drone poses as elements of `SE(3)`.
2. Generate **smooth and continuous trajectories** using splines on Lie groups.
3. Visualize the trajectory in 3D.

### Approach
1. Represent drone configurations (position + orientation) as elements of `SE(3)`.
2. Compute tangent vectors using logarithmic mapping between poses.
3. Use **B-spline interpolation** in the Lie algebra.
4. Map the interpolated results back to `SE(3)` using the exponential map.
5. Visualize position and orientation evolution in 3D.

### Pipeline
```
Waypoints (SE(3)) → Log Mapping → Spline Interpolation → Exp Mapping → Smooth Trajectory → Visualization
```

---

## ⚙️ Implementation Details

### Dependencies
Ensure you have the following installed:
```bash
python >= 3.8
numpy
scipy
matplotlib
liegroups  # custom or library
```

**Optional for visualization:**
```bash
plotly
open3d
```

**Install all dependencies:**
```bash
pip install -r requirements.txt
```

### Data Structures & Representations
- **SO(3)**: Represented using rotation matrices or quaternions.
- **SE(3)**: Represented as 4×4 homogeneous transformation matrices.
- **Lie algebra (se(3))**: Represented as 6D twist vectors `[ω, v]`.

### Trajectory Generation Algorithm
1. **Input**: Waypoints (poses in SE(3)).
2. Convert each pose to its logarithmic representation in `se(3)`.
3. Apply spline interpolation to generate intermediate points in tangent space.
4. Exponentiate back to `SE(3)` to retrieve continuous poses.
5. **Output**: Continuous trajectory of poses.

### Visualization
- 3D trajectory plotted using `matplotlib` or `plotly`.
- Each pose represented as:
  - **Position**: 3D point.
  - **Orientation**: Local coordinate frame.

**Example:**
```python
from visualization import plot_trajectory
plot_trajectory(poses)
```

---

## 📊 Results

The generated trajectories:
- Maintain geometric smoothness on `SE(3)`.
- Ensure orientation continuity.
- Enable feasible drone motion with no sudden jumps or rotations.

**Example outputs:**
- Smooth interpolated 3D path.
- Continuous rotation along the trajectory.
- Visual plots comparing Euclidean vs. Lie group interpolation.

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/yourusername/trajectory-planning-liegroups.git
cd trajectory-planning-liegroups

# Install dependencies
pip install -r requirements.txt

# Run main script
python main.py
```

**Example usage:**
```bash
python main.py --waypoints data/waypoints.npy --method spline
```

**Outputs will be saved in:**
```
/results/
```

---

## 🔮 Future Work

- Incorporate dynamic constraints (velocity, acceleration limits).
- Extend to multi-drone coordination using Lie group consensus.
- Implement trajectory optimization on manifolds.
- Real-time control integration with ROS and PX4.

---

## 📚 References

1. Sola, J. (2018). *Lie Groups for 2D and 3D Transformations*.
2. Barfoot, T. D. (2017). *State Estimation for Robotics*.
3. Park, F. C., & Ravani, B. (1997). *Smooth invariant interpolation of rotations*.
4. Hertzberg, C., et al. (2013). *Integrating Generic Sensor Fusion Algorithms with Sound State Representations through Encapsulation of Manifolds*.

---

## 👥 Authors

**Trajectory Planning Internship Team**

- **Supervised by**: Dr. Roberto Tron
- **Developed by**: Tanish Katial
- **Affiliation**: Boston University

---

## 📄 License

This project is released under the [MIT License](LICENSE).