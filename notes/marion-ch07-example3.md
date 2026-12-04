# Example 7.3 — Projectile Motion in Cartesian and Polar Coordinates

**Date:** December 4, 2026  
**Project:** 01 — Computational Classical Mechanics

## 1. Reference

Classical Dynamics of Particles and Systems  
Marion and Thornton  
Chapter 7, Example 7.3

## 2. Objective

To derive the equations of motion of a projectile under uniform gravity in two dimensions using Cartesian and polar coordinates within the Lagrangian framework.

## 3. Physical Assumptions

- The particle has a constant mass $m$.
- The gravitational acceleration $g$ is constant.
- Air resistance is neglected.
- Motion is restricted to two dimensions.
- The positive y-axis points vertically upward.

## 4. Cartesian Coordinates

### 4.1 Generalized Coordinates

$$
q_1=x,\qquad q_2=y
$$

### 4.2 Kinetic Energy

$$
T=\frac{1}{2}m(\dot{x}^2+\dot{y}^2)
$$

### 4.3 Potential Energy

$$
V=mgy
$$

### 4.4 Lagrangian

$$
L=T-V
$$

Therefore,

$$
L=\frac{1}{2}m(\dot{x}^2+\dot{y}^2)-mgy
$$

### 4.5 Euler–Lagrange Equations

The general Euler–Lagrange equation is

$$
\frac{d}{dt}\left(\frac{\partial L}{\partial \dot{q}_i}\right)
-\frac{\partial L}{\partial q_i}=0
$$

For the x-coordinate,

$$
\frac{\partial L}{\partial \dot{x}}=m\dot{x}
$$

$$
\frac{\partial L}{\partial x}=0
$$

Therefore,

$$
m\ddot{x}=0
$$

For the y-coordinate,

$$
\frac{\partial L}{\partial \dot{y}}=m\dot{y}
$$

$$
\frac{\partial L}{\partial y}=-mg
$$

Therefore,

$$
m\ddot{y}+mg=0
$$

### 4.6 Equations of Motion

$$
\boxed{\ddot{x}=0}
$$

$$
\boxed{\ddot{y}=-g}
$$

Integrating with respect to time gives

$$
x(t)=x_0+v_{x,0}t
$$

$$
y(t)=y_0+v_{y,0}t-\frac{1}{2}gt^2
$$

## 5. Polar Coordinates

### 5.1 Coordinate Transformation

The angle $\theta$ is measured counterclockwise from the positive x-axis.

$$
x=r\cos\theta
$$

$$
y=r\sin\theta
$$

Differentiating with respect to time,

$$
\dot{x}=\dot{r}\cos\theta-r\dot{\theta}\sin\theta
$$

$$
\dot{y}=\dot{r}\sin\theta+r\dot{\theta}\cos\theta
$$

Consequently,

$$
\dot{x}^2+\dot{y}^2=\dot{r}^2+r^2\dot{\theta}^2
$$

### 5.2 Kinetic Energy

$$
T=\frac{1}{2}m(\dot{r}^2+r^2\dot{\theta}^2)
$$

### 5.3 Potential Energy

$$
V=mgr\sin\theta
$$

### 5.4 Lagrangian

$$
L=\frac{1}{2}m(\dot{r}^2+r^2\dot{\theta}^2)-mgr\sin\theta
$$

### 5.5 Radial Equation of Motion

For the generalized coordinate $r$,

$$
\frac{\partial L}{\partial \dot{r}}=m\dot{r}
$$

$$
\frac{\partial L}{\partial r}
=mr\dot{\theta}^2-mg\sin\theta
$$

Substituting into the Euler–Lagrange equation,

$$
m\ddot{r}-mr\dot{\theta}^2+mg\sin\theta=0
$$

Therefore,

$$
\boxed{\ddot{r}=r\dot{\theta}^2-g\sin\theta}
$$

### 5.6 Angular Equation of Motion

For the generalized coordinate $\theta$,

$$
\frac{\partial L}{\partial \dot{\theta}}
=mr^2\dot{\theta}
$$

Taking the time derivative,

$$
\frac{d}{dt}(mr^2\dot{\theta})
=m(2r\dot{r}\dot{\theta}+r^2\ddot{\theta})
$$

The partial derivative with respect to $\theta$ is

$$
\frac{\partial L}{\partial \theta}
=-mgr\cos\theta
$$

Substituting into the Euler–Lagrange equation,

$$
2r\dot{r}\dot{\theta}+r^2\ddot{\theta}
+gr\cos\theta=0
$$

For $r>0$,

$$
\boxed{
\ddot{\theta}
=-\frac{2\dot{r}\dot{\theta}}{r}
-\frac{g\cos\theta}{r}
}
$$

## 6. Comparison and Discussion

The Cartesian formulation produces two uncoupled differential equations.

In contrast, the polar formulation produces coupled nonlinear differential equations.

Although the mathematical representations differ, both describe the same physical system.

The polar formulation also introduces a coordinate singularity at $r=0$.

## 7. Future Computational Investigation

The next stage of this project will investigate:

- Numerical integration in Cartesian coordinates.
- Numerical integration in polar coordinates.
- Comparison of numerical and analytical solutions.
- Numerical error and convergence.
- Energy conservation.
- The influence of coordinate singularities on numerical accuracy.

## 8. Conclusion

The equations of motion have been derived in both Cartesian and polar coordinates using the Lagrangian formulation.

These equations establish the mathematical foundation for subsequent computational investigations.
