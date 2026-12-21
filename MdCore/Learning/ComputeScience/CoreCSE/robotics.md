

# 26 · ROBOTICS & AUTONOMOUS SYSTEMS

Robotics combines computer science, control theory, electronics, mechanics, mathematics, artificial intelligence, and real-time computing to build machines capable of perceiving, reasoning about, and interacting with the physical world.

A robot is not simply a programmable mechanical device. It is an integrated cyber-physical system that continuously connects sensing, computation, decision-making, actuation, and feedback.

```text
             PHYSICAL ENVIRONMENT
                     |
                     v
              +-------------+
              |   SENSORS   |
              | Camera, IMU |
              | LiDAR, GPS  |
              +-------------+
                     |
                     v
              +-------------+
              | PERCEPTION  |
              | Localization|
              | Environment |
              | understanding
              +-------------+
                     |
                     v
              +-------------+
              |  PLANNING   |
              | Task, Path, |
              | Motion      |
              +-------------+
                     |
                     v
              +-------------+
              |  CONTROL    |
              | Trajectory  |
              | Tracking    |
              +-------------+
                     |
                     v
              +-------------+
              | ACTUATORS   |
              | Motors,     |
              | Servos      |
              +-------------+
                     |
                     v
              PHYSICAL ENVIRONMENT
```

The cycle repeats continuously. Sensor observations update the robot's internal understanding of the world, and control commands influence the physical environment.

---

# 26.1 ROBOTICS FOUNDATIONS

## Robotics Definition

**Robotics** is the interdisciplinary field concerned with designing, constructing, programming, controlling, and operating robots.

**Robot:** A programmable physical system that can sense its environment and perform actions through mechanical or electronic components.

**Autonomous robot:** A robot capable of making operational decisions and executing tasks with limited or no continuous human intervention.

**Autonomy:** The degree to which a system can perform tasks independently while adapting to environmental conditions.

## Core Disciplines

| Discipline | Contribution |
|---|---|
| Computer science | Algorithms, software, data structures |
| Mathematics | Geometry, linear algebra, probability |
| Mechanical engineering | Structure, mechanisms, actuators |
| Electrical engineering | Circuits, motors, power electronics |
| Control theory | Feedback and system stability |
| Artificial intelligence | Perception, reasoning, learning |
| Embedded systems | Hardware-level computation |
| Networking | Robot communication and coordination |
| Real-time systems | Predictable execution and deadlines |

## Fundamental Robot Components

### 1. Mechanical Structure

The physical body of a robot.

Includes:

- Chassis and frame
- Wheels and tracks
- Links and joints
- Robotic arms
- Gears and transmissions
- End effectors
- Suspension systems

### 2. Sensors

Sensors collect information about the robot and its surroundings.

Examples:

- Cameras
- LiDAR
- Radar
- Ultrasonic sensors
- Infrared sensors
- Encoders
- Inertial Measurement Units (IMUs)
- GPS/GNSS receivers
- Force and torque sensors

### 3. Actuators

Actuators convert control signals into physical actions.

Examples:

- DC motors
- Brushless DC motors
- Servo motors
- Stepper motors
- Hydraulic actuators
- Pneumatic actuators
- Linear actuators

### 4. Processing System

The computational platform executes robot software.

Examples:

- Microcontrollers
- Microprocessors
- Single-board computers
- Embedded Linux systems
- GPU-enabled computing platforms
- Real-time controllers

### 5. Power System

Supplies electrical or mechanical energy.

Includes:

- Lithium-ion batteries
- Battery management systems
- DC-DC converters
- Motor drivers
- Power distribution boards
- Charging systems

### 6. Software System

Coordinates the robot's behavior.

Typical responsibilities:

- Sensor acquisition
- State estimation
- Perception
- Planning
- Motion control
- Communication
- Fault detection
- Safety supervision

## Robot Classification

| Category | Characteristics | Examples |
|---|---|---|
| Fixed industrial | Stationary, programmed workspace | Assembly arms |
| Mobile | Moves through an environment | Delivery robots |
| Manipulator | Performs object manipulation | Robotic arms |
| Humanoid | Human-like body structure | Research humanoids |
| Aerial | Operates in the air | Quadcopters |
| Underwater | Operates underwater | ROVs, AUVs |
| Legged | Uses articulated legs | Quadruped robots |
| Collaborative | Designed to work alongside people | Collaborative arms |
| Autonomous vehicle | Navigates with limited human input | Self-driving cars |
| Swarm | Coordinates multiple agents | Multi-robot systems |

## Degrees of Freedom

**Degree of Freedom (DoF):** An independent variable describing a possible movement or configuration of a mechanical system.

A rigid body in three-dimensional space has six degrees of freedom:

- Three translational: X, Y, Z.
- Three rotational: roll, pitch, yaw.

```text
                Z
                |
                |       Yaw
                |
                +---------- Y
               /
              /
             X

Translations:
Tx, Ty, Tz

Rotations:
Roll, Pitch, Yaw
```

A robotic arm may have six or more independently controlled joints, allowing it to position and orient an end effector in three-dimensional space.

Important distinctions:

- **Joint count:** Number of joints.
- **Degrees of freedom:** Number of independent configuration variables.
- **Workspace:** Region reachable by the robot.
- **Reachability:** Whether a desired position can be attained.
- **Dexterity:** Ability to achieve different end-effector configurations.

## Robot Autonomy Levels

Autonomy is better understood as a spectrum than as a single binary property.

| Level | Behavior |
|---|---|
| Teleoperation | Human directly controls actions |
| Assisted operation | System supports human decisions |
| Supervised autonomy | Robot acts independently under supervision |
| Conditional autonomy | Robot operates independently within defined conditions |
| High autonomy | Robot handles a broad range of operational conditions |
| Full autonomy | Robot operates without routine human intervention within its defined mission |

Autonomy does not eliminate the need for safety systems, monitoring, or human intervention procedures.

---

# 26.2 MATHEMATICAL FOUNDATIONS FOR ROBOTICS

Robotics depends heavily on mathematical representations of physical space, movement, uncertainty, and forces.

## Linear Algebra

Linear algebra represents positions, orientations, transformations, and systems of equations.

Important concepts:

- Scalars
- Vectors
- Matrices
- Matrix multiplication
- Matrix inversion
- Eigenvalues and eigenvectors
- Linear transformations
- Vector spaces
- Orthogonal matrices
- Singular Value Decomposition (SVD)

A position vector in three-dimensional space:

\[
\mathbf{p} =
\begin{bmatrix}
x\\y\\z
\end{bmatrix}
\]

A rotation matrix transforms a vector's orientation:

\[
\mathbf{p}'=R\mathbf{p}
\]

For a valid three-dimensional rotation matrix:

\[
R^TR=I
\]

\[
\det(R)=1
\]

## Calculus

Calculus describes changes in position, velocity, acceleration, and forces.

Position:

\[
x(t)
\]

Velocity:

\[
v(t)=\frac{dx(t)}{dt}
\]

Acceleration:

\[
a(t)=\frac{d^2x(t)}{dt^2}
\]

For rotational motion, angular velocity and angular acceleration describe changes in orientation.

## Probability and Statistics

Physical measurements contain noise and uncertainty.

Important concepts:

- Probability distributions
- Gaussian distributions
- Conditional probability
- Bayes' theorem
- Covariance
- Correlation
- Maximum likelihood estimation
- Bayesian estimation
- State estimation

Gaussian noise is commonly modeled as:

\[
x \sim \mathcal{N}(\mu,\sigma^2)
\]

A multivariate Gaussian:

\[
\mathbf{x}\sim\mathcal{N}(\boldsymbol{\mu},\Sigma)
\]

Here, \(\Sigma\) represents the covariance matrix.

## Optimization

Robotics uses optimization to find efficient or safe solutions.

Applications include:

- Inverse kinematics
- Trajectory generation
- Path planning
- SLAM
- Sensor calibration
- Model predictive control
- Resource allocation

A generic optimization problem:

\[
\min_{\mathbf{x}} f(\mathbf{x})
\]

subject to:

\[
g_i(\mathbf{x})\leq 0
\]

\[
h_j(\mathbf{x})=0
\]

## Numerical Methods

Many robotic problems have no simple closed-form solution.

Common numerical methods:

- Newton-Raphson
- Gradient descent
- Gauss-Newton
- Levenberg-Marquardt
- Numerical integration
- Least-squares estimation
- Conjugate gradient
- Sequential quadratic programming

---

# 26.3 COORDINATE SYSTEMS AND TRANSFORMATIONS

Robots operate in multiple coordinate frames. A robot must understand how its components and observations relate spatially.

## Coordinate Frames

A coordinate frame defines an origin and a set of axes used to describe positions and orientations.

Common robotics frames:

| Frame | Description |
|---|---|
| World frame | Global reference environment |
| Map frame | Reference frame for a constructed map |
| Odometry frame | Locally continuous motion reference |
| Base frame | Robot body reference |
| Sensor frame | Camera, LiDAR, or IMU reference |
| Joint frame | Reference attached to a joint |
| Tool frame | End-effector reference |

Example:

```text
WORLD FRAME
    |
    +---- MAP FRAME
              |
              +---- ROBOT BASE
                       |
                       +---- CAMERA
                       |
                       +---- LIDAR
                       |
                       +---- ROBOT ARM
                                  |
                                  +---- TOOL FRAME
```

## Cartesian Coordinates

A point in 2D:

\[
\mathbf{p} =
\begin{bmatrix}
x\\y
\end{bmatrix}
\]

A point in 3D:

\[
\mathbf{p} =
\begin{bmatrix}
x\\y\\z
\end{bmatrix}
\]

## Homogeneous Coordinates

Homogeneous coordinates combine rotation and translation into a single matrix representation.

A 3D point becomes:

\[
\tilde{\mathbf{p}}=
\begin{bmatrix}
x\\y\\z\\1
\end{bmatrix}
\]

A rigid-body transformation:

\[
T =
\begin{bmatrix}
R&t\\
0&1
\end{bmatrix}
\]

Where:

- \(R\): 3 × 3 rotation matrix.
- \(t\): 3 × 1 translation vector.

Transformation:

\[
\tilde{\mathbf{p}}_B =
T_{BA}\tilde{\mathbf{p}}_A
\]

The notation \(T_{BA}\) means the transformation that expresses coordinates from frame A in frame B.

## Transformation Composition

Multiple transformations can be combined.

\[
T_{CA}=T_{CB}T_{BA}
\]

Example:

```text
Camera -> Robot Base -> World

T_world_camera =
    T_world_base
    *
    T_base_camera
```

The order of multiplication matters.

## Rotation Representations

### Euler Angles

Three sequential rotations commonly represented as:

- Roll
- Pitch
- Yaw

Advantages:

- Intuitive interpretation.
- Compact representation.
- Useful for many control interfaces.

Limitations:

- Rotation order matters.
- Can suffer from gimbal lock.
- Interpolation can be problematic.

### Rotation Matrices

Advantages:

- Direct mathematical representation.
- Easy composition.
- No Euler-angle singularity.

Limitations:

- Nine values for three rotational degrees of freedom.
- Numerical errors may cause loss of orthogonality.

### Quaternions

A quaternion:

\[
q=w+xi+yj+zk
\]

Unit quaternion condition:

\[
w^2+x^2+y^2+z^2=1
\]

Advantages:

- Compact orientation representation.
- Avoids Euler-angle gimbal lock.
- Efficient composition and interpolation.

Common application: orientation estimation and motion interpolation.

### Axis-Angle Representation

A rotation is described using:

- A unit rotation axis.
- An angle of rotation.

Useful in geometric reasoning and optimization.

## Coordinate Frame Errors

Incorrect transformations can cause:

- Robot arms moving in the wrong direction.
- Misaligned camera observations.
- Incorrect object positions.
- Unstable localization.
- Failed grasping.
- Navigation errors.

Frame conventions must be documented consistently, including units, handedness, axis direction, and timestamp.

---

# 26.4 ROBOT KINEMATICS

Kinematics describes robot motion without directly considering the forces responsible for that motion.

It relates joint positions, velocities, and accelerations to the robot's position and orientation.

## Robot Configuration

A robot configuration is a vector of independent joint variables.

\[
\mathbf{q}=
\begin{bmatrix}
q_1\\q_2\\\vdots\\q_n
\end{bmatrix}
\]

For a revolute joint, the variable is an angle.

For a prismatic joint, the variable is a linear displacement.

## Forward Kinematics

**Forward Kinematics (FK):** Calculates the position and orientation of the end effector from known joint configurations.

\[
T=f(\mathbf{q})
\]

Example: A two-link planar robotic arm.

<diagram omitted>

Let:

- \(L_1,L_2\): Link lengths.
- \(\theta_1,\theta_2\): Joint angles.

End-effector position:

\[
x=L_1\cos\theta_1+
L_2\cos(\theta_1+\theta_2)
\]

\[
y=L_1\sin\theta_1+
L_2\sin(\theta_1+\theta_2)
\]

The equations determine where the end effector is located.

## Denavit-Hartenberg Parameters

The Denavit-Hartenberg (DH) convention is a systematic method for describing transformations between successive robot links.

Four parameters:

| Parameter | Meaning |
|---|---|
| \(a_i\) | Link length |
| \(\alpha_i\) | Link twist |
| \(d_i\) | Link offset |
| \(\theta_i\) | Joint angle |

The standard DH transformation matrix:

\[
T_i^{i-1} =
\begin{bmatrix}
\cos\theta_i & -\sin\theta_i\cos\alpha_i & \sin\theta_i\sin\alpha_i & a_i\cos\theta_i\\
\sin\theta_i & \cos\theta_i\cos\alpha_i & -\cos\theta_i\sin\alpha_i & a_i\sin\theta_i\\
0 & \sin\alpha_i & \cos\alpha_i & d_i\\
0 & 0 & 0 & 1
\end{bmatrix}
\]

The complete forward transformation is obtained by multiplying the link transformations in sequence.

Note: Modified DH conventions use a different frame assignment and matrix order. A model must consistently use one convention.

## Inverse Kinematics

**Inverse Kinematics (IK):** Calculates joint configurations required to achieve a desired end-effector position and orientation.

\[
\mathbf{q}=f^{-1}(T_{\text{desired}})
\]

Unlike forward kinematics, inverse kinematics may have:

- Multiple solutions.
- No solution.
- Infinite solutions.
- Singular configurations.

For a two-link planar arm:

\[
\cos\theta_2=
\frac{x^2+y^2-L_1^2-L_2^2}
{2L_1L_2}
\]

Then:

\[
\theta_2=\cos^{-1}(\cos\theta_2)
\]

\[
\theta_1=
\operatorname{atan2}(y,x)
-
\operatorname{atan2}
(L_2\sin\theta_2,L_1+L_2\cos\theta_2)
\]

There may be two elbow configurations: elbow-up and elbow-down.

### Numerical Inverse Kinematics

For more complicated robots, numerical approaches are common.

A typical iterative approach:

1. Choose an initial joint configuration.
2. Compute the current end-effector pose.
3. Calculate the pose error.
4. Estimate the Jacobian.
5. Update joint variables.
6. Repeat until convergence or a stopping condition.

## Robot Jacobian

The Jacobian maps joint velocities to end-effector velocities.

\[
\dot{\mathbf{x}}=J(\mathbf{q})\dot{\mathbf{q}}
\]

Where:

- \(\dot{\mathbf{x}}\): End-effector linear and angular velocity.
- \(J\): Robot Jacobian.
- \(\dot{\mathbf{q}}\): Joint velocity vector.

For a suitable full-rank Jacobian:

\[
\dot{\mathbf{q}}=J^{-1}\dot{\mathbf{x}}
\]

For redundant or singular systems, a pseudoinverse or damped least-squares method may be used.

## Singularities

A singularity occurs when the Jacobian loses rank.

Consequences:

- Loss of movement capability in certain directions.
- Extremely large joint velocities for small Cartesian movements.
- Poor numerical conditioning.
- Reduced controllability in specific directions.

Damped least squares:

\[
\dot{\mathbf{q}}=
J^T(JJ^T+\lambda^2I)^{-1}
\dot{\mathbf{x}}
\]

The damping factor \(\lambda\) helps manage near-singular configurations.

## Redundant Robots

A robot is redundant when it has more degrees of freedom than required for a specified task.

For example, a seven-joint arm may perform a six-dimensional end-effector pose task.

Redundancy can support:

- Obstacle avoidance.
- Joint-limit avoidance.
- Energy optimization.
- Improved dexterity.
- Secondary task execution.

---

# 26.5 ROBOT DYNAMICS AND MOTION CONTROL

Dynamics studies the relationship between forces, torques, and motion.

Kinematics describes how a robot moves; dynamics explains why it moves that way.

## Newton-Euler Mechanics

Newton's second law:

\[
F=ma
\]

Rotational dynamics:

\[
\tau=I\alpha
\]

Where:

- \(F\): Force.
- \(m\): Mass.
- \(a\): Linear acceleration.
- \(\tau\): Torque.
- \(I\): Moment of inertia.
- \(\alpha\): Angular acceleration.

## Lagrangian Mechanics

The Lagrangian is:

\[
L=T-V
\]

Where:

- \(T\): Kinetic energy.
- \(V\): Potential energy.

For generalized coordinates \(q_i\):

\[
\frac{d}{dt}
\left(
\frac{\partial L}{\partial \dot q_i}
\right)
-
\frac{\partial L}{\partial q_i}
=Q_i
\]

This formulation is especially useful for deriving equations of motion for multi-joint robots.

## Robot Manipulator Dynamics

A common manipulator dynamics model:

\[
M(q)\ddot q+
C(q,\dot q)\dot q+
g(q)+
\tau_f
=
\tau
\]

Where:

- \(M(q)\): Inertia matrix.
- \(C(q,\dot q)\dot q\): Coriolis and centrifugal effects.
- \(g(q)\): Gravity terms.
- \(\tau_f\): Friction and other modeled disturbances.
- \(\tau\): Applied joint torques.

This model is central to advanced robot control.

## Differential Drive Kinematics

A differential-drive robot uses two independently controlled wheels.

```text
       FRONT
         ^
         |
    +---------+
    | ROBOT   |
    |         |
    O         O
  Left      Right
  wheel     wheel
```

Let:

- \(v_L\): Left wheel linear velocity.
- \(v_R\): Right wheel linear velocity.
- \(r\): Wheel radius.
- \(b\): Distance between wheels.

Linear velocity:

\[
v=\frac{v_R+v_L}{2}
\]

Angular velocity:

\[
\omega=\frac{v_R-v_L}{b}
\]

If wheel angular velocities are used:

\[
v_L=r\omega_L
\]

\[
v_R=r\omega_R
\]

The robot's planar motion can be represented as:

\[
\dot{x}=v\cos\theta
\]

\[
\dot{y}=v\sin\theta
\]

\[
\dot{\theta}=\omega
\]

This model is widely used for mobile robot navigation.

## Motion Profiles

A robot must move smoothly rather than simply jumping between target positions.

Common profiles:

- Trapezoidal velocity profiles.
- Triangular velocity profiles.
- S-curve acceleration profiles.
- Polynomial trajectories.
- Minimum-jerk trajectories.

Jerk is the rate of change of acceleration:

\[
j(t)=\frac{da(t)}{dt}
\]

Reducing jerk can improve mechanical life, passenger comfort, and object-handling stability.

## Trajectory Representation

A trajectory specifies the desired motion over time.

\[
q_d(t),\quad \dot q_d(t),\quad \ddot q_d(t)
\]

A complete trajectory can include:

- Position.
- Velocity.
- Acceleration.
- Time.
- Orientation.
- Constraints.

## Impedance and Admittance Control

**Impedance control:** Defines a desired dynamic relationship between position error and interaction force.

A simplified model:

\[
M_d\ddot{x}+B_d\dot{x}+K_dx=F
\]

**Admittance control:** Uses measured force to generate desired motion.

These methods are valuable in human-robot interaction, compliant manipulation, and assembly tasks.

---

# 26.6 SENSORS AND ACTUATORS

## Sensor Fundamentals

A sensor converts a physical quantity into a measurable signal.

Important sensor characteristics:

| Characteristic | Meaning |
|---|---|
| Accuracy | Closeness to the true value |
| Precision | Repeatability of measurements |
| Resolution | Smallest distinguishable change |
| Sensitivity | Output change per input change |
| Range | Operating measurement interval |
| Latency | Measurement delay |
| Noise | Unwanted measurement variation |
| Drift | Gradual measurement deviation |
| Bandwidth | Frequency range of useful response |

Accuracy and precision are different. A sensor can produce highly repeatable but systematically incorrect readings.

## Sensor Classification

### Proprioceptive Sensors

Measure the robot's internal state.

Examples:

- Wheel encoders.
- Joint encoders.
- IMUs.
- Motor current sensors.
- Temperature sensors.
- Battery voltage sensors.

### Exteroceptive Sensors

Measure the external environment.

Examples:

- Cameras.
- LiDAR.
- Radar.
- Ultrasonic sensors.
- Depth cameras.
- GPS/GNSS.
- Microphones.

## Inertial Measurement Unit

An IMU commonly combines:

- Accelerometer.
- Gyroscope.
- Sometimes magnetometer.

Accelerometers measure specific force, not simply gravity-free linear acceleration. Gyroscopes measure angular velocity.

IMUs provide high-rate motion information but accumulate errors when integrated over time.

This is why IMU measurements are often fused with wheel odometry, GNSS, visual observations, or other sensors.

## LiDAR

**Light Detection and Ranging** measures distance using emitted and reflected laser light.

Common outputs:

- 2D scans.
- 3D point clouds.
- Range measurements.
- Reflectivity or intensity information.

Applications:

- Obstacle detection.
- Mapping.
- Localization.
- Autonomous navigation.
- Industrial measurement.

## Cameras

Types include:

- Monocular cameras.
- Stereo cameras.
- RGB-D cameras.
- Event cameras.
- Thermal cameras.
- Fisheye cameras.

Each type provides different information and has different limitations.

## Radar

Radar measures reflected radio waves.

Advantages:

- Works in many poor-visibility conditions.
- Can estimate relative velocity using Doppler effects.
- Useful for vehicle detection and tracking.

Limitations include lower angular resolution in many configurations and complex multipath reflections.

## Sensor Fusion

Sensor fusion combines observations from multiple sensors to produce a more reliable estimate.

Example:

```text
       CAMERA -----------+
                         |
       LIDAR ------------+
                         |
       IMU --------------+----> SENSOR FUSION
                         |           |
       ENCODERS ---------+           v
                                   STATE
       GNSS -------------+        ESTIMATE
```

Common approaches:

- Complementary filters.
- Kalman filters.
- Extended Kalman Filters (EKF).
- Unscented Kalman Filters (UKF).
- Particle filters.
- Factor graph optimization.

## Actuator Fundamentals

An actuator produces physical movement or force.

### DC Motors

Commonly used for mobile robots and mechanisms.

Important characteristics:

- Torque.
- Speed.
- Voltage.
- Current.
- Efficiency.
- Stall current.
- Thermal limits.

### Brushless DC Motors

BLDC motors use electronic commutation rather than mechanical brushes.

Applications:

- Drones.
- Autonomous vehicles.
- Industrial robots.
- High-performance mobile robots.

### Servo Motors

A servo system typically combines:

- Motor.
- Position or velocity sensing.
- Controller.
- Drive electronics.

A servo motor is often used when controlled position, velocity, or torque is required.

### Stepper Motors

Move in discrete steps.

Advantages:

- Simple position control in suitable applications.
- Useful at low speeds.
- Can operate open-loop under carefully controlled conditions.

Limitations:

- Missed steps can cause position error.
- Torque falls with speed.
- Resonance and heating require consideration.

### Actuator Control Electronics

Typical signal and power chain:

```text
ROBOT CONTROLLER
       |
       v
MOTOR CONTROL SIGNAL
       |
       v
MOTOR DRIVER / ESC
       |
       v
ELECTRIC MOTOR
       |
       v
MECHANICAL MOVEMENT
       |
       v
ENCODER FEEDBACK
       |
       +--------> CONTROLLER
```

Important concepts:

- PWM.
- H-bridge.
- Electronic speed controller.
- Current limiting.
- Torque control.
- Encoder feedback.
- Thermal protection.

---

# 26.7 EMBEDDED ROBOTICS

Embedded robotics combines microcontrollers, sensors, actuators, communication protocols, and real-time software.

## Embedded Processing Architecture

A typical robot may contain several computing layers.

```text
+--------------------------------------+
|       HIGH-LEVEL COMPUTER            |
|                                      |
| ROS 2, Navigation, Vision, Planning  |
+------------------+-------------------+
                   |
             Ethernet / CAN
                   |
+------------------v-------------------+
|       LOW-LEVEL CONTROLLER            |
|                                      |
| MCU, RTOS, Motor Control, Encoders   |
+------------------+-------------------+
                   |
             GPIO / PWM / ADC
                   |
+------------------v-------------------+
|       PHYSICAL HARDWARE               |
| Motors, Sensors, Drivers, Power      |
+--------------------------------------+
```

The high-level computer handles computationally intensive tasks. The low-level controller handles time-critical hardware operations.

## Microcontroller Platforms

Common families and platforms:

- ARM Cortex-M.
- STM32.
- ESP32.
- RP2040.
- AVR.
- PIC.
- NXP microcontrollers.

Selection depends on:

- CPU performance.
- Memory.
- Timers.
- ADC capability.
- PWM channels.
- Communication interfaces.
- Power consumption.
- Real-time requirements.
- Toolchain and ecosystem.

## Communication Protocols

| Protocol | Typical Use |
|---|---|
| UART | Serial communication |
| SPI | High-speed peripheral communication |
| I²C | Sensor and peripheral communication |
| CAN | Robust distributed control |
| CAN FD | Higher-throughput CAN communication |
| USB | Peripheral connectivity |
| Ethernet | High-bandwidth communication |
| RS-485 | Industrial serial networks |
| PWM | Motor and actuator control |
| GPIO | Digital input/output |

## Embedded Software Architecture

Common software components:

- Hardware abstraction layer.
- Device drivers.
- Sensor acquisition.
- Motor-control loops.
- Communication stack.
- State machine.
- Diagnostics.
- Watchdog.
- Fault handling.

## Real-Time Operating Systems

An RTOS provides scheduling and synchronization mechanisms for tasks with timing requirements.

Examples:

- FreeRTOS.
- Zephyr.
- ThreadX.
- QNX.
- VxWorks.

Important concepts:

- Task priorities.
- Preemption.
- Interrupt service routines.
- Context switching.
- Semaphores.
- Mutexes.
- Message queues.
- Priority inversion.
- Deadline monitoring.
- Worst-case execution time.

## Real-Time Constraints

A task may need to finish within a defined deadline.

For example:

| Task | Illustrative period |
|---|---:|
| Motor control | 1 ms |
| Encoder processing | 1–5 ms |
| IMU acquisition | 1–10 ms |
| Navigation update | 20–100 ms |
| High-level task planning | 100–1000 ms |

These are examples, not universal design requirements.

A missed deadline may be a safety or performance failure even when the computation eventually completes.

## Hardware-in-the-Loop Testing

Hardware-in-the-Loop (HIL) connects real control hardware to a simulated environment.

```text
+------------------+
| ROBOT CONTROLLER |
| Real Hardware    |
+--------+---------+
         |
         v
+------------------+
| REAL-TIME        |
| SIMULATOR        |
+--------+---------+
         |
         v
+------------------+
| SIMULATED ROBOT  |
| Sensors / Motors |
| Physical Model   |
+------------------+
```

HIL helps test control logic and failure behavior without exposing a complete physical robot to every experimental condition.

---

# 26.8 CONTROL SYSTEMS

Control theory is fundamental to robotics because robots must regulate physical behavior despite disturbances, uncertainty, and changing operating conditions.

## Open-Loop Control

An open-loop controller sends commands without measuring the resulting output.

```text
REFERENCE ---> CONTROLLER ---> PLANT ---> OUTPUT
```

Advantages:

- Simple.
- Low computational overhead.

Limitations:

- Cannot automatically correct disturbances.
- Sensitive to model errors.
- Cannot verify whether the desired output was achieved.

## Closed-Loop Control

A closed-loop system uses feedback.

```text
        +-----------------------------+
        |                             |
        v                             |
REFERENCE ---> COMPARATOR ---> CONTROLLER
                  ^                    |
                  |                    v
                  +---- SENSOR <--- PLANT
```

The error is:

\[
e(t)=r(t)-y(t)
\]

Where:

- \(r(t)\): Desired reference.
- \(y(t)\): Measured output.
- \(e(t)\): Control error.

## PID Control

A Proportional-Integral-Derivative controller combines three control terms.

\[
u(t)=K_pe(t)+
K_i\int e(t)dt+
K_d\frac{de(t)}{dt}
\]

### Proportional Term

\[
u_P=K_pe(t)
\]

Responds to the current error.

### Integral Term

\[
u_I=K_i\int e(t)dt
\]

Accumulates historical error and helps eliminate steady-state error.

### Derivative Term

\[
u_D=K_d\frac{de(t)}{dt}
\]

Responds to the rate of error change and can improve damping.

### PID Limitations

- Poor tuning may cause oscillations.
- Integral windup can occur during actuator saturation.
- Derivative action amplifies measurement noise.
- A single tuning may not work across all operating conditions.

Common improvements:

- Anti-windup.
- Derivative filtering.
- Gain scheduling.
- Feedforward compensation.
- Cascaded control.

## Cascaded Control

Many robots use multiple nested control loops.

```text
POSITION CONTROLLER
        |
        v
VELOCITY CONTROLLER
        |
        v
CURRENT / TORQUE CONTROLLER
        |
        v
MOTOR
```

Inner loops generally operate faster than outer loops.

## State-Space Representation

A linear dynamic system:

\[
\dot{x}=Ax+Bu
\]

\[
y=Cx+Du
\]

Where:

- \(x\): State vector.
- \(u\): Control input.
- \(y\): Output.
- \(A,B,C,D\): System matrices.

This representation supports modern control theory.

## Stability

A system is stable if its response remains bounded under the relevant stability definition and assumptions.

Important stability concepts:

- BIBO stability.
- Lyapunov stability.
- Asymptotic stability.
- Exponential stability.
- Robust stability.

Lyapunov's direct method analyzes stability using an energy-like scalar function \(V(x)\).

A common sufficient condition for asymptotic stability near an equilibrium is:

\[
V(x)>0
\]

\[
\dot V(x)<0
\]

for nonzero states in the region of interest.

## Model Predictive Control

**Model Predictive Control (MPC)** repeatedly solves a finite-horizon optimization problem.

At each control step:

1. Estimate the current state.
2. Predict future system behavior.
3. Optimize a sequence of control inputs.
4. Apply the first input.
5. Repeat using new measurements.

Generic objective:

\[
\min_{u_{0:H-1}}
\sum_{k=0}^{H-1}
\left(
\|x_k-x_k^{ref}\|_Q^2+
\|u_k\|_R^2
\right)
+
\|x_H-x_H^{ref}\|_P^2
\]

Subject to system dynamics and operational constraints.

MPC is useful for:

- Autonomous driving.
- Drone trajectory tracking.
- Mobile robot navigation.
- Robotic manipulation.
- Energy-aware control.

Its practical limitations include computational cost, model mismatch, and the need to meet control deadlines.

## Other Control Approaches

| Method | Main idea |
|---|---|
| State feedback | Control using estimated internal state |
| LQR | Optimal linear quadratic control |
| Adaptive control | Adjust controller behavior as system changes |
| Robust control | Handle bounded uncertainty |
| Sliding-mode control | Drive system toward a sliding surface |
| Backstepping | Recursive nonlinear control design |
| Impedance control | Regulate interaction dynamics |
| Model-free control | Control without an explicit full physical model |
| Learning-based control | Use data-driven models or policies |

---

# 26.9 LOCALIZATION AND MAPPING

A mobile robot must estimate where it is and understand its environment.

## Localization

**Localization:** Estimating the robot's position and orientation relative to a reference frame.

A robot pose in 2D:

\[
\mathbf{x}=
\begin{bmatrix}
x\\y\\\theta
\end{bmatrix}
\]

A 3D pose includes three translational and three rotational components.

## Odometry

Odometry estimates movement using internal measurements.

Examples:

- Wheel encoder odometry.
- Visual odometry.
- Inertial odometry.
- Leg odometry.

Odometry is useful for short-term motion estimation but accumulates drift.

## Absolute and Relative Localization

| Type | Description | Examples |
|---|---|---|
| Relative | Estimates movement from previous state | Wheel odometry |
| Absolute | Estimates pose relative to an external reference | GNSS |
| Map-based | Matches observations against a map | LiDAR localization |
| Visual | Uses image features or visual geometry | Visual localization |

## Bayesian Localization

A robot can represent its uncertainty about its location using a probability distribution.

Bayes' rule:

\[
P(x|z)=
\frac{P(z|x)P(x)}{P(z)}
\]

Where:

- \(x\): Robot state.
- \(z\): Sensor observation.
- \(P(x)\): Prior belief.
- \(P(z|x)\): Observation likelihood.
- \(P(x|z)\): Updated belief.

## Kalman Filter

The Kalman Filter estimates the state of a linear system with Gaussian noise assumptions.

Prediction:

\[
\hat{x}_{k|k-1}=A\hat{x}_{k-1|k-1}+Bu_k
\]

Covariance prediction:

\[
P_{k|k-1}=AP_{k-1|k-1}A^T+Q
\]

Measurement update:

\[
K_k=P_{k|k-1}H^T
(HP_{k|k-1}H^T+R)^{-1}
\]

\[
\hat{x}_{k|k}=
\hat{x}_{k|k-1}+
K_k(z_k-H\hat{x}_{k|k-1})
\]

## Extended Kalman Filter

The EKF extends Kalman filtering to nonlinear systems by locally linearizing the motion and observation models using Jacobians.

Common robotics applications:

- IMU and wheel odometry fusion.
- Visual-inertial estimation.
- Mobile robot localization.
- GNSS and inertial fusion.

## Particle Filter

A particle filter represents a probability distribution using weighted samples called particles.

```text
PARTICLES
   |
   v
MOTION UPDATE
   |
   v
SENSOR MEASUREMENT
   |
   v
WEIGHT CALCULATION
   |
   v
RESAMPLING
   |
   v
UPDATED STATE DISTRIBUTION
```

Particle filters are particularly useful for nonlinear and non-Gaussian estimation problems.

## Mapping

Mapping creates a representation of the environment.

Common representations:

### Occupancy Grid

Divides the environment into cells with occupancy probabilities.

Each cell can represent:

- Occupied.
- Free.
- Unknown.

### Point Cloud

A collection of spatial points, usually generated by LiDAR or depth cameras.

### Feature Map

Stores identifiable landmarks or visual features.

### Topological Map

Represents places and their connectivity as a graph.

### Semantic Map

Adds object or scene meaning, such as:

- Door.
- Corridor.
- Human.
- Table.
- Road.
- Charging station.

---

# 26.10 SIMULTANEOUS LOCALIZATION AND MAPPING (SLAM)

SLAM is the process of estimating a robot's trajectory while simultaneously constructing or refining a map of an initially unknown environment.

## The SLAM Problem

A robot does not initially know:

- Its exact position.
- The exact structure of the environment.
- The precise locations of observed landmarks.

However, it must estimate both.

```text
          UNKNOWN ENVIRONMENT
                   |
                   v
             ROBOT MOVES
                   |
                   v
            SENSOR OBSERVATIONS
                   |
                   v
           ESTIMATE ROBOT POSE
                   |
                   v
              UPDATE MAP
                   |
                   v
            REPEAT SLAM CYCLE
```

## SLAM Formulation

A simplified probabilistic formulation:

\[
P(x_{0:t},m|z_{1:t},u_{1:t})
\]

Where:

- \(x_{0:t}\): Robot trajectory.
- \(m\): Map.
- \(z_{1:t}\): Sensor observations.
- \(u_{1:t}\): Motion or control inputs.

The objective is to estimate the most probable trajectory and map given observations and motion information.

## SLAM Components

### 1. Front-End Processing

Converts raw sensor data into useful constraints.

Examples:

- Feature extraction.
- Scan matching.
- Visual feature tracking.
- LiDAR correspondence.
- Loop-closure detection.

### 2. Back-End Optimization

Optimizes the estimated trajectory and map.

Common approaches:

- Pose graph optimization.
- Bundle adjustment.
- Factor graph optimization.
- Nonlinear least squares.

### 3. Loop Closure

Loop closure occurs when the robot recognizes a previously visited location.

It provides a constraint that can correct accumulated drift.

### 4. Map Optimization

The system adjusts estimated poses and landmarks to satisfy sensor and motion constraints as consistently as possible.

## SLAM Types

| Type | Sensor / Method |
|---|---|
| LiDAR SLAM | Laser range measurements |
| Visual SLAM | Camera images |
| Visual-Inertial SLAM | Camera and IMU |
| RGB-D SLAM | Color and depth |
| 2D SLAM | Planar environment |
| 3D SLAM | Three-dimensional mapping |
| Semantic SLAM | Mapping with semantic understanding |

## Visual SLAM

Visual SLAM uses camera images to estimate camera motion and map structure.

Common concepts:

- Feature detection.
- Feature matching.
- Optical flow.
- Epipolar geometry.
- Triangulation.
- Bundle adjustment.
- Loop closure.
- Visual-inertial fusion.

Representative systems and research projects include ORB-SLAM family implementations and RTAB-Map.

## SLAM Challenges

- Sensor noise.
- Motion blur.
- Dynamic objects.
- Repetitive environments.
- Lighting changes.
- Feature-poor surfaces.
- Computational limitations.
- Long-term map consistency.
- Loop-closure false positives.

SLAM does not guarantee a globally correct map. Sensor calibration, environment characteristics, and estimation assumptions strongly affect results.

---

# 26.11 COMPUTER VISION FOR ROBOTICS

Computer vision enables robots to interpret visual information from cameras.

## Image Processing Foundations

An image can be represented as a two-dimensional array of pixel values.

For an RGB image:

\[
I(x,y)=
\begin{bmatrix}
R(x,y)\\
G(x,y)\\
B(x,y)
\end{bmatrix}
\]

Important concepts:

- Image acquisition.
- Color spaces.
- Filtering.
- Convolution.
- Edge detection.
- Feature extraction.
- Segmentation.
- Object detection.
- Object tracking.
- Depth estimation.

## Camera Models

### Pinhole Camera Model

A simplified camera projection:

\[
u=f_x\frac{X}{Z}+c_x
\]

\[
v=f_y\frac{Y}{Z}+c_y
\]

Where:

- \(X,Y,Z\): 3D point in camera coordinates.
- \(f_x,f_y\): Focal lengths in pixel units.
- \(c_x,c_y\): Principal point.
- \(u,v\): Image coordinates.

### Camera Calibration

Calibration estimates camera parameters.

Intrinsic parameters:

- Focal lengths.
- Principal point.
- Lens distortion.

Extrinsic parameters:

- Camera position.
- Camera orientation relative to another coordinate frame.

Accurate calibration is essential for visual navigation and manipulation.

## Classical Computer Vision

Important algorithms:

- Canny edge detection.
- Harris corner detection.
- FAST.
- ORB.
- SIFT.
- SURF.
- Hough transform.
- RANSAC.
- Optical flow.
- Stereo matching.

## Deep Learning for Vision

Modern robot vision uses neural networks for:

- Object detection.
- Semantic segmentation.
- Instance segmentation.
- Pose estimation.
- Depth estimation.
- Object tracking.
- Scene understanding.

Common model families:

- CNNs.
- YOLO family.
- Faster R-CNN.
- Mask R-CNN.
- Vision Transformers.
- Segment Anything family.
- Foundation vision models.

The choice depends on latency, accuracy, hardware, licensing, and safety requirements.

## Object Detection and Tracking

Detection identifies objects in a frame.

Tracking associates detections over time.

Example:

```text
CAMERA FRAME 1
      |
      v
OBJECT DETECTION
      |
      v
OBJECT ASSOCIATION
      |
      v
STATE ESTIMATION
      |
      v
CAMERA FRAME 2
      |
      v
UPDATED TRACKS
```

Common tracking approaches:

- Kalman-filter-based tracking.
- SORT.
- Deep SORT.
- ByteTrack.
- Optical-flow tracking.

## Visual Servoing

Visual servoing uses camera information directly in robot control.

Two broad types:

- Image-Based Visual Servoing (IBVS).
- Position-Based Visual Servoing (PBVS).

Applications:

- Robotic grasping.
- Object alignment.
- Visual tracking.
- Precision manipulation.

---

# 26.12 PATH AND MOTION PLANNING

Planning determines how a robot should move from an initial state to a goal.

## Path vs Trajectory

| Path | Trajectory |
|---|---|
| Geometric route | Route with time information |
| Describes spatial movement | Describes movement over time |
| May ignore velocity | Includes velocity and acceleration |
| Focuses on where to move | Focuses on where and when to move |

## Configuration Space

Configuration space, or C-space, represents all possible robot configurations.

Obstacles in physical space become forbidden configurations in C-space.

A valid configuration must satisfy collision and mechanical constraints.

## Graph-Based Planning

### Breadth-First Search

Finds a shortest path in an unweighted graph.

### Dijkstra's Algorithm

Finds shortest paths with nonnegative edge costs.

### A* Search

Uses a heuristic to guide search.

\[
f(n)=g(n)+h(n)
\]

Where:

- \(g(n)\): Cost from start to current node.
- \(h(n)\): Estimated cost to goal.

An admissible heuristic does not overestimate the true remaining cost.

## Sampling-Based Planning

Useful in high-dimensional configuration spaces.

### Probabilistic Roadmap (PRM)

1. Sample configurations.
2. Reject configurations in collision.
3. Connect nearby valid configurations.
4. Search the resulting graph.

### Rapidly Exploring Random Tree (RRT)

1. Begin with the start configuration.
2. Sample a random configuration.
3. Find the nearest tree node.
4. Extend toward the sample.
5. Reject collisions.
6. Repeat until the goal region is reached.

### RRT*

An asymptotically optimal extension of RRT under suitable assumptions.

## Potential Field Planning

Defines attractive forces toward the goal and repulsive forces away from obstacles.

\[
F_{\text{total}}=
F_{\text{attractive}}+
F_{\text{repulsive}}
\]

Advantages:

- Conceptually simple.
- Computationally lightweight.

Limitations:

- Local minima.
- Oscillation.
- Difficult narrow passages.
- Sensitivity to parameter choices.

## Optimization-Based Planning

A trajectory may be optimized using:

- Smoothness.
- Obstacle clearance.
- Time.
- Energy.
- Dynamic feasibility.
- Control effort.

Example objective:

\[
J=
w_1J_{\text{obstacle}}+
w_2J_{\text{smoothness}}+
w_3J_{\text{time}}+
w_4J_{\text{energy}}
\]

## Motion Planning Constraints

A useful planner must consider:

- Collision avoidance.
- Joint limits.
- Velocity limits.
- Acceleration limits.
- Torque limits.
- Curvature constraints.
- Dynamic feasibility.
- Environmental uncertainty.

A geometrically collision-free path may still be impossible for a robot to execute safely.

---

# 26.13 AUTONOMOUS NAVIGATION

Autonomous navigation integrates perception, localization, mapping, planning, and control.

## Navigation Architecture

```text
              SENSOR INPUTS
                   |
                   v
             PERCEPTION
                   |
                   v
            LOCALIZATION
                   |
                   v
             WORLD MODEL
                   |
                   v
             GLOBAL PLANNER
                   |
                   v
             LOCAL PLANNER
                   |
                   v
              CONTROLLER
                   |
                   v
               ACTUATORS
                   |
                   v
                ROBOT
```

## Global Planning

Computes a route from the initial position to the destination.

Typical algorithms:

- A*.
- Dijkstra.
- D*.
- D* Lite.
- Theta*.

## Local Planning

Computes immediate motion commands while considering nearby obstacles and dynamic conditions.

Examples:

- Dynamic Window Approach (DWA).
- Timed Elastic Band (TEB).
- Model Predictive Control.
- Velocity obstacles.
- Sampling-based local planners.

## Costmaps

A costmap represents how difficult or dangerous different locations are for a robot.

Costmap layers can include:

- Static map.
- Obstacle layer.
- Inflation layer.
- Voxel layer.
- Semantic layer.

The robot may assign higher costs to locations close to obstacles, even when those locations are technically collision-free.

## Obstacle Avoidance

Obstacle avoidance may use:

- Geometric collision checks.
- Sensor-based reactive avoidance.
- Velocity obstacles.
- Dynamic prediction.
- Predictive control.
- Learned policies.

Dynamic obstacle avoidance must consider moving objects and their predicted trajectories.

## Navigation Challenges

- Narrow corridors.
- Crowded spaces.
- Moving pedestrians.
- Wheel slippage.
- Uneven terrain.
- Sensor occlusion.
- Localization loss.
- Dynamic environmental changes.

## Navigation Performance Metrics

| Metric | Meaning |
|---|---|
| Goal success rate | Fraction of missions completed |
| Path length | Distance traveled |
| Completion time | Mission duration |
| Collision rate | Frequency of collisions |
| Localization error | Difference from reference pose |
| Energy consumption | Power or energy used |
| Recovery rate | Ability to recover from failure |
| Smoothness | Quality of executed motion |

---

# 26.14 ROS 2 ARCHITECTURE

**Robot Operating System 2 (ROS 2)** is an open-source middleware ecosystem for developing robotic applications.

ROS 2 is not itself an operating system. It provides communication, execution, discovery, tooling, and integration facilities on top of supported operating systems.

## ROS 2 Architecture

```text
+--------------------------------------+
|           ROBOT APPLICATION          |
|                                      |
| Navigation | Perception | Control    |
+--------------------------------------+
                   |
                   v
+--------------------------------------+
|               ROS 2                 |
|                                      |
| Nodes | Topics | Services | Actions  |
| Parameters | Launch | Lifecycle     |
+--------------------------------------+
                   |
                   v
+--------------------------------------+
|               RMW                    |
|       ROS Middleware Interface       |
+--------------------------------------+
                   |
                   v
+--------------------------------------+
|                DDS                   |
|       Data Distribution Service      |
+--------------------------------------+
                   |
                   v
+--------------------------------------+
|             NETWORK / OS             |
+--------------------------------------+
```

ROS 2 commonly uses DDS-based middleware, although the architecture supports different middleware implementations through the RMW abstraction.

## ROS 2 Nodes

A node is an independently executable unit of computation.

Examples:

- Camera driver node.
- LiDAR driver node.
- Localization node.
- Navigation node.
- Motor controller node.
- Object detection node.

## Topics

Topics support asynchronous publish-subscribe communication.

```text
CAMERA NODE
     |
     | publishes /camera/image
     v
VISION NODE
     |
     | publishes /detected_objects
     v
PLANNING NODE
```

Typical topic data:

- Images.
- Point clouds.
- IMU readings.
- Odometry.
- Joint states.
- Velocity commands.

## Services

Services provide request-response communication.

Example:

```text
CLIENT
  |
  | Request: Reset localization
  v
SERVICE SERVER
  |
  | Response: Success / Failure
  v
CLIENT
```

Suitable for operations that return a response relatively quickly.

## Actions

Actions support long-running operations with:

- Goal submission.
- Feedback.
- Result.
- Cancellation.

Example: Navigate to a destination.

```text
ACTION CLIENT
     |
     | Send navigation goal
     v
NAVIGATION SERVER
     |
     | Progress feedback
     |
     | Final result
     v
ACTION CLIENT
```

## Parameters

Parameters configure node behavior.

Examples:

- Maximum speed.
- Sensor topic name.
- Controller gains.
- Frame identifiers.
- Navigation tolerances.

## Quality of Service

ROS 2 uses QoS policies to control communication behavior.

Important policies:

| Policy | Purpose |
|---|---|
| Reliability | Reliable or best-effort delivery |
| Durability | Whether late subscribers receive previous samples |
| History | Stored message policy |
| Depth | Number of samples retained |
| Deadline | Expected publication interval |
| Lifespan | Maximum message validity duration |
| Liveliness | Detect publisher availability |

Sensor streams may use best-effort delivery when low latency is more important than retransmission. Critical command channels require deliberate reliability and freshness design.

## Executors and Callback Groups

Executors schedule callbacks.

Callback groups control whether callbacks may execute concurrently or must be serialized.

Important concerns:

- Callback latency.
- Deadlocks.
- Thread safety.
- Scheduling.
- Resource contention.
- Real-time predictability.

## TF2

TF2 maintains relationships between coordinate frames over time.

Example:

```text
map
 |
 +--- odom
       |
       +--- base_link
               |
               +--- camera_link
               |
               +--- lidar_link
```

It supports transformations between frames and timestamp-aware spatial reasoning.

## URDF and Xacro

**Unified Robot Description Format (URDF)** describes a robot's:

- Links.
- Joints.
- Visual geometry.
- Collision geometry.
- Inertial properties.

Xacro adds macros and reusable expressions to simplify robot descriptions.

## Common ROS 2 Ecosystem Packages

| Package / Project | Purpose |
|---|---|
| rclcpp | C++ client library |
| rclpy | Python client library |
| rosbag2 | Data recording and playback |
| RViz 2 | Visualization |
| TF2 | Coordinate transformations |
| Nav2 | Navigation framework |
| MoveIt 2 | Manipulation planning |
| robot_state_publisher | Robot state and TF publishing |
| ros2_control | Hardware abstraction and controllers |
| Gazebo | Robot simulation ecosystem |
| micro-ROS | ROS 2 integration for microcontrollers |

## ROS 2 Development Practices

- Use meaningful node and topic names.
- Document message units and coordinate frames.
- Define QoS deliberately.
- Separate hardware interfaces from application logic.
- Record reproducible datasets with rosbag2.
- Test nodes independently.
- Monitor CPU, memory, and communication latency.
- Avoid assuming ordinary ROS 2 execution is automatically hard real-time.
- Use suitable real-time operating-system and middleware configurations when deadlines require them.

---

# 26.15 ROBOT SIMULATION

Simulation enables robotic systems to be developed and evaluated without requiring a complete physical robot.

## Why Simulation Matters

- Reduces hardware development costs.
- Supports repeatable experiments.
- Enables controlled testing.
- Allows dangerous scenarios to be explored safely.
- Supports algorithm development.
- Enables large-scale testing.
- Facilitates reinforcement learning.

## Simulation Components

A robotics simulator may model:

- Rigid-body dynamics.
- Collision geometry.
- Contact forces.
- Sensors.
- Actuators.
- Materials.
- Lighting.
- Environment geometry.
- Robot controllers.
- Communication interfaces.

## Physics Engines

Physics engines approximate physical behavior numerically.

Important concepts:

- Collision detection.
- Contact resolution.
- Constraint solving.
- Rigid-body dynamics.
- Friction.
- Restitution.
- Integration methods.
- Numerical stability.

Simulation results depend on the accuracy of these models and their parameters.

## Robotics Simulators

| Simulator | Primary Use |
|---|---|
| Gazebo | General-purpose robotics simulation |
| Webots | Robot modeling and simulation |
| MuJoCo | Contact-rich physics and control research |
| CoppeliaSim | Robot simulation and prototyping |
| NVIDIA Isaac Sim | Robotics simulation and synthetic data |
| PyBullet | Physics simulation and experimentation |
| Stage | Lightweight mobile robot simulation |
| CARLA | Autonomous driving simulation |
| AirSim | Aerial and autonomous vehicle simulation |

The ecosystem and maintenance status of individual projects can change, so verify compatibility with the selected ROS 2 distribution and hardware.

## Digital Twins

A digital twin is a digital representation of a physical system that is maintained and updated using operational data.

It can include:

- Geometry.
- Dynamics.
- Sensor models.
- Operational state.
- Maintenance history.
- Performance metrics.
- Environmental information.

A simulation model is not automatically a digital twin. A digital twin generally requires a meaningful connection to the actual system and its evolving state.

## Sim-to-Real Transfer

Sim-to-real transfer applies knowledge or policies developed in simulation to physical robots.

Challenges:

- Friction mismatch.
- Motor differences.
- Sensor noise.
- Latency.
- Mechanical tolerances.
- Unmodeled disturbances.
- Environmental variability.

### Domain Randomization

Randomizes selected simulation parameters to improve robustness.

Examples:

- Mass.
- Friction.
- Lighting.
- Sensor noise.
- Camera position.
- Actuator response.
- Object properties.

The goal is to prevent a learned system from depending too strongly on one exact simulated environment.

---

# 26.16 REINFORCEMENT LEARNING FOR ROBOTICS

Reinforcement Learning (RL) enables an agent to learn behavior through interaction with an environment.

It is particularly relevant to robotics because physical systems must make sequential decisions under uncertainty.

## RL Formulation

A standard Markov Decision Process consists of:

\[
(S,A,P,R,\gamma)
\]

Where:

- \(S\): State space.
- \(A\): Action space.
- \(P\): Transition model.
- \(R\): Reward function.
- \(\gamma\): Discount factor.

The agent observes a state, selects an action, receives a reward, and transitions to a new state.

```text
             AGENT
               |
             ACTION
               |
               v
          ENVIRONMENT
               |
       +-------+-------+
       |               |
    REWARD          NEW STATE
       |               |
       +-------+-------+
               |
               v
             AGENT
```

## Robot State Space

A robot state might include:

- Joint positions.
- Joint velocities.
- Base position.
- Base orientation.
- IMU readings.
- Object position.
- Obstacle distances.
- Target position.

## Action Space

Actions may be:

- Discrete: move left, move right, stop.
- Continuous: motor torque, velocity, joint target.
- Hybrid: a combination of discrete and continuous actions.

## Reward Design

A robot's reward function should represent the intended task while discouraging unsafe or undesirable behavior.

Example:

\[
R=
w_1R_{\text{progress}}-
w_2C_{\text{collision}}-
w_3C_{\text{energy}}-
w_4C_{\text{smoothness}}
\]

A poorly designed reward may encourage unintended shortcuts or unsafe behavior.

## Common RL Algorithms

### Q-Learning

Learns action values for discrete action spaces.

\[
Q(s,a)\leftarrow Q(s,a)+
\alpha[
r+\gamma\max_{a'}Q(s',a')-Q(s,a)
]
\]

### Deep Q-Network

Uses a neural network to approximate Q-values.

Common features:

- Experience replay.
- Target network.
- Function approximation.

DQN is mainly suited to discrete action spaces.

### Policy Gradient

Optimizes a parameterized policy directly.

### Actor-Critic

Combines:

- Actor: Selects actions.
- Critic: Evaluates states or actions.

### Proximal Policy Optimization

PPO is a widely used policy-gradient algorithm with a clipped objective designed to limit overly large policy updates.

### Soft Actor-Critic

SAC is an off-policy actor-critic method that optimizes expected return and policy entropy. It is commonly used for continuous-control research.

### Twin Delayed DDPG

TD3 is an off-policy algorithm designed for continuous control, using twin critics and delayed actor updates.

## Robotics Applications

- Robotic grasping.
- Locomotion.
- Drone control.
- Manipulation.
- Navigation.
- Adaptive control.
- Energy-aware operation.
- Human-robot interaction.

## RL Challenges in Physical Robots

- Expensive physical interaction.
- Unsafe exploration.
- Sample inefficiency.
- Sensor noise.
- Sim-to-real mismatch.
- Reward exploitation.
- Non-stationary environments.
- Generalization failures.

## Safe Reinforcement Learning

Safety-aware methods include:

- Action constraints.
- Control barrier functions.
- Safety shields.
- Constrained MDPs.
- Safe exploration.
- Runtime monitoring.
- Verified fallback controllers.

A learned policy should not be treated as a safety mechanism merely because it performs well in simulation.

## Model-Based and Model-Free RL

| Model-based RL | Model-free RL |
|---|---|
| Uses a model of transitions | Learns behavior without an explicit transition model |
| Can plan through predicted outcomes | Learns from interaction |
| Model errors can cause poor decisions | Often requires substantial experience |
| Supports sample-efficient planning in suitable settings | Useful for complex systems where direct modeling is difficult |

---

# 26.17 MULTI-ROBOT SYSTEMS

Multi-robot systems coordinate multiple robots to complete tasks that may be difficult or inefficient for a single robot.

## Multi-Robot Architectures

### Centralized Architecture

A central controller coordinates all robots.

Advantages:

- Global coordination.
- Shared planning.
- Easier centralized optimization.

Limitations:

- Single point of failure.
- Communication dependency.
- Scaling challenges.

### Decentralized Architecture

Each robot makes decisions locally.

Advantages:

- Better fault isolation.
- Scalability.
- Local responsiveness.

Limitations:

- Coordination complexity.
- Inconsistent local decisions.
- Communication uncertainty.

### Hybrid Architecture

Combines centralized planning with decentralized execution.

## Multi-Robot Coordination

Typical problems:

- Task allocation.
- Path planning.
- Collision avoidance.
- Formation control.
- Coverage.
- Communication management.
- Resource sharing.

## Task Allocation

Assigns tasks to robots based on capabilities and costs.

Example:

| Robot | Capabilities |
|---|---|
| Robot A | Mapping and inspection |
| Robot B | Transport |
| Robot C | Manipulation |
| Robot D | Charging and logistics |

Optimization objective:

\[
\min \sum_{i,j}c_{ij}x_{ij}
\]

Where \(x_{ij}\) represents assignment of robot \(i\) to task \(j\).

## Formation Control

Maintains a desired geometric relationship between robots.

Applications:

- Drone formations.
- Convoy movement.
- Cooperative transport.
- Multi-agent exploration.

## Swarm Robotics

Swarm robotics uses many relatively simple robots that coordinate through local interactions.

Common properties:

- Decentralization.
- Emergent behavior.
- Scalability.
- Redundancy.
- Collective adaptation.

Examples:

- Search and rescue.
- Distributed exploration.
- Environmental monitoring.
- Agricultural robotics.

## Consensus Algorithms

Consensus enables distributed agents to agree on a shared value.

A simple consensus update:

\[
x_i(k+1)=
\sum_{j\in N_i}w_{ij}x_j(k)
\]

Where:

- \(N_i\): Neighbors of agent \(i\).
- \(w_{ij}\): Communication weights.

Convergence depends on communication graph connectivity and update assumptions.

## Multi-Agent Reinforcement Learning

Multi-Agent RL (MARL) studies agents learning in environments where other agents also act and adapt.

Important concepts:

- Cooperative learning.
- Competitive learning.
- Mixed-motive environments.
- Centralized training.
- Decentralized execution.
- Credit assignment.
- Non-stationarity.
- Communication learning.

MARL is related to game theory, but it focuses on learning policies through interaction rather than only analyzing strategic equilibria.

---

# 26.18 AUTONOMOUS VEHICLES

Autonomous vehicles combine sensing, perception, localization, planning, control, and safety engineering.

## Autonomous Vehicle Architecture

```text
               SENSORS
     Camera | Radar | LiDAR | GNSS
                  |
                  v
              PERCEPTION
                  |
                  v
              SENSOR FUSION
                  |
                  v
              LOCALIZATION
                  |
                  v
            ENVIRONMENT MODEL
                  |
                  v
             BEHAVIOR PLANNING
                  |
                  v
             MOTION PLANNING
                  |
                  v
                CONTROL
                  |
                  v
        STEERING / BRAKING / DRIVE
```

## Autonomous Vehicle Sensors

| Sensor | Primary Function |
|---|---|
| Camera | Visual scene understanding |
| Radar | Range and relative velocity |
| LiDAR | Geometric distance measurement |
| GNSS | Global positioning |
| IMU | Motion and orientation estimation |
| Wheel encoder | Vehicle motion estimation |
| Ultrasonic | Short-range obstacle sensing |

## Perception

Vehicle perception identifies and tracks:

- Vehicles.
- Pedestrians.
- Cyclists.
- Road boundaries.
- Traffic signs.
- Traffic lights.
- Lane markings.
- Road obstacles.

## Sensor Fusion

Combines sensor observations to estimate object positions, velocities, and classifications.

Fusion approaches may be:

- Early fusion.
- Intermediate fusion.
- Late fusion.

Each has different trade-offs in computational cost, robustness, and information preservation.

## Localization

Vehicle localization combines:

- GNSS.
- IMU.
- Wheel odometry.
- LiDAR maps.
- Camera features.

High-precision localization may use map matching and differential or corrected GNSS.

## Behavior Planning

Behavior planning determines what the vehicle should do.

Examples:

- Follow lane.
- Change lane.
- Yield.
- Stop.
- Overtake.
- Merge.
- Navigate an intersection.

## Motion Planning

Generates a feasible trajectory while respecting vehicle dynamics and surrounding traffic.

Important constraints:

- Maximum acceleration.
- Braking limits.
- Steering limits.
- Road boundaries.
- Collision avoidance.
- Passenger comfort.

## Vehicle Control

Controls:

- Steering.
- Throttle.
- Braking.
- Gear selection where applicable.

Common methods:

- PID.
- Pure Pursuit.
- Stanley controller.
- LQR.
- MPC.

## SAE Automation Levels

The SAE J3016 framework defines driving automation levels from 0 to 5.

| Level | Description |
|---|---|
| 0 | No driving automation |
| 1 | Driver assistance |
| 2 | Partial driving automation |
| 3 | Conditional driving automation |
| 4 | High driving automation |
| 5 | Full driving automation |

The levels distinguish driving-task automation and the role of the human driver. They are not simply measures of how intelligent a vehicle appears.

## Autonomous Vehicle Challenges

- Weather.
- Low visibility.
- Road construction.
- Unusual traffic behavior.
- Occlusion.
- Rare events.
- Sensor degradation.
- Localization failure.
- Cybersecurity.
- Human-machine interaction.
- Operational design domain limitations.

---

# 26.19 INDUSTRIAL ROBOTICS

Industrial robotics focuses on automation in manufacturing, logistics, and industrial processes.

## Industrial Robot Types

<diagram omitted>

### Cartesian Robots

Move along linear axes.

Applications:

- Pick-and-place.
- CNC systems.
- Material handling.

### SCARA Robots

Selective Compliance Assembly Robot Arms are commonly used for high-speed planar assembly.

### Articulated Robots

Use multiple rotary joints.

Applications:

- Welding.
- Painting.
- Assembly.
- Handling.

### Delta Robots

Parallel-linkage robots used for high-speed picking and sorting.

### Collaborative Robots

Cobots are designed to work in shared spaces with humans under defined safety requirements.

## Industrial Automation Concepts

- Programmable Logic Controllers (PLCs).
- Human-Machine Interfaces (HMIs).
- Supervisory Control and Data Acquisition (SCADA).
- Manufacturing Execution Systems (MES).
- Industrial Ethernet.
- OPC UA.
- Industrial IoT.
- Digital twins.

## Robot Programming

Common approaches:

- Teach pendant programming.
- Offline programming.
- Graphical programming.
- Script-based programming.
- ROS-based integration.
- PLC-based coordination.

## Industrial Applications

- Welding.
- Painting.
- Assembly.
- Palletizing.
- Packaging.
- Quality inspection.
- Machine tending.
- Material handling.
- Warehouse automation.

## Industrial Robot Metrics

- Cycle time.
- Throughput.
- Repeatability.
- Accuracy.
- Payload.
- Reach.
- Availability.
- Mean Time Between Failures (MTBF).
- Mean Time To Repair (MTTR).
- Overall Equipment Effectiveness (OEE).

Accuracy and repeatability are different. A robot can repeat the same incorrect position very consistently.

---

# 26.20 HUMAN-ROBOT INTERACTION

Human-Robot Interaction (HRI) studies how humans and robots communicate, cooperate, and share physical or operational environments.

## Interaction Types

| Type | Description |
|---|---|
| Teleoperation | Human directly controls the robot |
| Supervisory control | Human oversees autonomous behavior |
| Collaboration | Human and robot work together |
| Physical interaction | Robot and human exchange forces |
| Social interaction | Robot communicates socially |
| Shared autonomy | Human input and robot autonomy are combined |

## Human Input Methods

- Joystick.
- Touchscreen.
- Voice.
- Gesture.
- Eye tracking.
- Wearable sensors.
- Brain-computer interfaces.

## Shared Control

Shared control combines human commands with automated assistance.

Example:

A human directs a robotic arm toward an object, while the robot automatically avoids obstacles and limits dangerous forces.

## HRI Design Considerations

- Predictability.
- Transparency.
- Explainability.
- User trust.
- Physical safety.
- Accessibility.
- Privacy.
- Cognitive workload.
- Communication feedback.

## Physical Human-Robot Interaction

Robots operating near humans may require:

- Force sensing.
- Torque sensing.
- Collision detection.
- Compliant control.
- Speed and separation monitoring.
- Emergency stopping.
- Safe workspace design.

---

# 26.21 SAFETY AND RELIABILITY ENGINEERING

Robotics introduces physical hazards because software decisions can directly cause movement, force, or energy transfer.

Safety must be designed into the system rather than added only after development.

## Hazard Identification

A hazard is a potential source of harm.

Examples:

- Unexpected robot movement.
- Excessive force.
- Pinch points.
- Battery overheating.
- Electrical shock.
- Loss of braking.
- Uncontrolled motion.
- Communication failure.
- Sensor malfunction.

## Risk Assessment

A simplified risk model:

\[
Risk=Likelihood\times Severity
\]

Real safety assessments may use additional dimensions such as exposure, avoidability, and diagnostic coverage.

## Safety Engineering Methods

### Failure Mode and Effects Analysis

FMEA identifies possible failure modes and evaluates their consequences.

Common fields:

- Component.
- Failure mode.
- Cause.
- Effect.
- Severity.
- Occurrence.
- Detection.
- Mitigation.

### Fault Tree Analysis

FTA works backward from a hazardous top-level event to identify combinations of contributing failures.

### Failure Mode, Effects, and Criticality Analysis

FMECA extends FMEA with criticality analysis.

### Hazard and Operability Study

HAZOP systematically identifies deviations from intended operation.

## Functional Safety

Functional safety ensures that safety-related control systems perform their intended safety functions when required.

Relevant standards and frameworks include:

- ISO 12100 — Machinery risk assessment and risk reduction.
- ISO 10218 — Industrial robot safety.
- ISO/TS 15066 — Collaborative robot guidance.
- IEC 61508 — Functional safety of electrical/electronic/programmable electronic systems.
- ISO 13849 — Safety-related parts of control systems.
- ISO 26262 — Road vehicle functional safety.
- ISO 21448 — Safety of the Intended Functionality (SOTIF).

The applicable standard depends on the robot type, application, jurisdiction, and deployment environment. This list is not a substitute for a formal standards assessment.

## Emergency Stop

An emergency stop is a safety function intended to stop hazardous movement.

Important distinction:

- A software command to stop is not automatically an emergency-stop function.
- Safety-related stopping must be designed and validated according to applicable requirements.
- Restart behavior must not create unexpected movement.

## Fault-Tolerant Design

Methods include:

- Redundant sensors.
- Independent safety controllers.
- Watchdog timers.
- Fault detection.
- Safe-state transitions.
- Hardware interlocks.
- Power isolation.
- Communication timeouts.
- Degraded operating modes.

## Reliability Metrics

Mean Time Between Failures:

\[
MTBF=\frac{\text{Total operating time}}
{\text{Number of failures}}
\]

Availability, under a simplified repairable-system model:

\[
A=
\frac{MTBF}{MTBF+MTTR}
\]

Reliability engineering should also consider environmental conditions, component aging, maintenance practices, and common-cause failures.

---

# 26.22 ROBOTICS CYBERSECURITY

Robots are cyber-physical systems. Their cybersecurity is inseparable from physical safety.

## Attack Surfaces

- Wireless interfaces.
- Ethernet.
- Debug ports.
- Firmware.
- ROS 2 communication.
- Remote management.
- Cloud services.
- Camera and sensor interfaces.
- Third-party packages.
- Update mechanisms.

## Security Threats

| Threat | Potential Consequence |
|---|---|
| Unauthorized control | Unsafe movement |
| Firmware compromise | Persistent manipulation |
| Sensor spoofing | Incorrect perception |
| Denial of service | Loss of robot functionality |
| Data theft | Exposure of operational information |
| Replay attacks | Reuse of stale commands |
| Supply-chain compromise | Malicious dependencies |
| Privilege escalation | Unauthorized system access |

## ROS 2 Security

ROS 2 supports security mechanisms built around DDS Security, including:

- Authentication.
- Access control.
- Cryptographic protection.
- Governance configuration.
- Permissions.

Security deployment requires correct configuration and key management.

## Secure Robotics Practices

- Use authenticated communication.
- Encrypt sensitive network traffic.
- Restrict exposed services.
- Separate safety-critical networks.
- Secure firmware updates.
- Maintain software inventories.
- Apply least privilege.
- Validate commands and message freshness.
- Monitor system behavior.
- Protect credentials and certificates.
- Test recovery and incident response.

## Safety and Security Relationship

A cybersecurity failure can create a safety hazard.

For example:

```text
COMPROMISED SENSOR
       |
       v
INCORRECT ENVIRONMENT MODEL
       |
       v
UNSAFE PLANNING DECISION
       |
       v
UNSAFE ACTUATION
       |
       v
PHYSICAL HARM
```

Safety engineering and cybersecurity engineering must therefore cooperate throughout the robot lifecycle.

---

# 26.23 ROBOTICS SOFTWARE AND COMPUTATIONAL ECOSYSTEM

Robotics development requires multiple programming languages, libraries, tools, and simulation environments.

## Programming Languages

| Language | Common Robotics Role |
|---|---|
| C | Embedded programming and hardware control |
| C++ | High-performance robotics software |
| Python | Prototyping, AI, research, automation |
| Rust | Memory-safe embedded and systems software |
| MATLAB | Modeling, control, signal processing |
| Julia | Numerical computing and optimization |
| Lua | Embedded scripting and simulation |
| Java | Selected robotics and application systems |

## Core Libraries and Frameworks

### Mathematical and Numerical Computing

- NumPy.
- SciPy.
- Eigen.
- Armadillo.
- SymPy.

### Computer Vision

- OpenCV.
- Open3D.
- PCL (Point Cloud Library).
- Kornia.
- PyTorch.
- TensorFlow.

### Robotics Middleware

- ROS 2.
- micro-ROS.
- DDS implementations.
- ros2_control.

### Planning and Optimization

- OMPL.
- MoveIt 2.
- CasADi.
- Ceres Solver.
- g2o.
- GTSAM.
- OSQP.

### Reinforcement Learning

- Gymnasium.
- Stable-Baselines3.
- RLlib.
- CleanRL.
- TorchRL.

### Simulation

- Gazebo.
- MuJoCo.
- Webots.
- PyBullet.
- Isaac Sim.
- CARLA.

## Development and Debugging Tools

- GCC and Clang.
- CMake.
- GDB.
- Valgrind.
- AddressSanitizer.
- Git.
- Docker.
- Linux.
- VS Code.
- RViz 2.
- Foxglove.
- rosbag2.
- Wireshark.

## Embedded Debugging

Useful interfaces and tools:

- SWD.
- JTAG.
- UART debugging.
- Logic analyzers.
- Oscilloscopes.
- CAN analyzers.
- Power analyzers.

## Hardware Platforms

### Low-Level

- STM32 development boards.
- ESP32.
- Raspberry Pi Pico.
- Arduino-compatible boards.

### High-Level

- Raspberry Pi.
- NVIDIA Jetson.
- x86 industrial computers.
- Embedded Linux platforms.

### Robot Hardware

- Differential-drive chassis.
- Servo-based arms.
- BLDC motor systems.
- LiDAR modules.
- Depth cameras.
- IMUs.
- Motor controllers.

Hardware selection must account for processing load, real-time requirements, power, thermal design, interface availability, and long-term maintainability.

---

# 26.24 ROBOTICS SYSTEM INTEGRATION AND ENGINEERING WORKFLOW

A successful robot is an integrated system, not merely a collection of individually functioning components.

## System Engineering Workflow

```text
1. REQUIREMENTS
       |
       v
2. SYSTEM ARCHITECTURE
       |
       v
3. MECHANICAL / ELECTRICAL DESIGN
       |
       v
4. EMBEDDED FIRMWARE
       |
       v
5. ROBOTICS SOFTWARE
       |
       v
6. SIMULATION
       |
       v
7. HARDWARE INTEGRATION
       |
       v
8. TESTING AND VALIDATION
       |
       v
9. DEPLOYMENT
       |
       v
10. MONITORING AND MAINTENANCE
```

## Interface Contracts

Every subsystem should define:

- Input data.
- Output data.
- Units.
- Coordinate frames.
- Update frequency.
- Maximum latency.
- Failure behavior.
- Timeout behavior.
- Valid operating range.

For example, a velocity command should clearly specify whether velocity is measured in meters per second, radians per second, or another unit.

## Testing Strategy

### Unit Testing

Tests individual software components.

### Integration Testing

Tests communication and behavior between components.

### Simulation Testing

Tests behavior in virtual environments.

### Hardware-in-the-Loop Testing

Tests real control hardware against simulated physical behavior.

### System Testing

Tests the integrated robot against mission requirements.

### Field Testing

Evaluates the robot in representative real-world conditions.

## Verification vs Validation

- **Verification:** Did we build the system correctly according to specifications?
- **Validation:** Did we build the right system for the intended operational need?

## Observability

Robot observability includes:

- Logs.
- Telemetry.
- Sensor diagnostics.
- State estimates.
- Controller status.
- Battery health.
- Error counters.
- Timing measurements.
- Network statistics.

Operational data helps identify faults that are difficult to reproduce in development environments.

---

# 26.25 PRACTICAL ROBOTICS LABORATORIES

The following projects progress from mathematical foundations to integrated autonomous systems.

## Laboratory 1 — Coordinate Transformations

**Objective:** Understand spatial transformations.

Tasks:

- Create 2D and 3D coordinate frames.
- Implement translation and rotation.
- Compose transformation matrices.
- Convert Euler angles to quaternions.
- Visualize frame relationships.

Tools:

- Python.
- NumPy.
- Matplotlib.
- SciPy.

Deliverable: Coordinate transformation library with test cases.

## Laboratory 2 — Forward and Inverse Kinematics

**Objective:** Model a planar robotic arm.

Tasks:

- Create a two-link arm model.
- Implement forward kinematics.
- Implement analytical inverse kinematics.
- Test multiple configurations.
- Visualize unreachable positions.
- Explore singularities.

Deliverable: Interactive 2D robotic arm simulator.

## Laboratory 3 — Differential Drive Robot

**Objective:** Understand mobile robot motion.

Tasks:

- Model wheel velocities.
- Implement differential-drive kinematics.
- Simulate straight-line movement.
- Simulate turning.
- Add encoder noise.
- Compare ideal and noisy odometry.

Deliverable: Mobile robot odometry simulator.

## Laboratory 4 — PID Motor Control

**Objective:** Implement closed-loop control.

Tasks:

- Model a motor.
- Implement PID.
- Tune controller gains.
- Evaluate overshoot.
- Measure settling time.
- Introduce actuator saturation.
- Implement anti-windup.

Deliverable: Motor control simulation and performance report.

## Laboratory 5 — Sensor Fusion

**Objective:** Estimate robot motion using multiple sensors.

Tasks:

- Simulate IMU readings.
- Simulate wheel encoder measurements.
- Introduce measurement noise.
- Implement an EKF.
- Compare against individual sensor estimates.

Deliverable: Sensor-fusion state estimator.

## Laboratory 6 — Mobile Robot Simulation

**Objective:** Build a mobile robot in simulation.

Tasks:

- Create a differential-drive robot.
- Add simulated LiDAR.
- Add odometry.
- Create a simple environment.
- Visualize sensor readings.
- Implement obstacle detection.

Tools:

- Gazebo or Webots.
- ROS 2.
- RViz 2.

Deliverable: Simulated mobile robot.

## Laboratory 7 — ROS 2 Communication

**Objective:** Understand ROS 2 communication architecture.

Tasks:

- Create publisher and subscriber nodes.
- Implement a service.
- Implement an action.
- Configure parameters.
- Explore QoS.
- Record and replay sensor messages.

Deliverable: Modular ROS 2 application.

## Laboratory 8 — SLAM and Mapping

**Objective:** Construct an environment map.

Tasks:

- Simulate LiDAR scans.
- Implement scan matching.
- Run a suitable SLAM package.
- Visualize map updates.
- Explore loop closure.
- Evaluate localization drift.

Deliverable: A map generated from simulated robot movement.

## Laboratory 9 — Autonomous Navigation

**Objective:** Navigate a robot to a goal.

Tasks:

- Load an occupancy grid.
- Configure localization.
- Configure a global planner.
- Configure a local controller.
- Add obstacle avoidance.
- Test recovery behavior.

Tools:

- ROS 2.
- Nav2.
- Gazebo.
- RViz 2.

Deliverable: Autonomous navigation demonstration.

## Laboratory 10 — Computer Vision

**Objective:** Build a visual perception system.

Tasks:

- Capture images.
- Perform image preprocessing.
- Detect objects.
- Track objects across frames.
- Estimate object positions where depth information is available.
- Evaluate inference latency.

Deliverable: Object detection and tracking application.

## Laboratory 11 — Reinforcement Learning for Robotics

**Objective:** Train an agent for a simulated control task.

Tasks:

- Create a Gymnasium environment.
- Define state and action spaces.
- Design reward functions.
- Train a PPO or SAC agent.
- Evaluate generalization.
- Test safety constraints.

Deliverable: Trained robot policy with evaluation results.

## Laboratory 12 — Industrial Robotic Manipulation

**Objective:** Develop a pick-and-place workflow.

Tasks:

- Model a robotic arm.
- Define the end effector.
- Implement inverse kinematics.
- Plan collision-free motion.
- Simulate grasping.
- Test object placement.

Tools:

- ROS 2.
- MoveIt 2.
- Gazebo or another compatible simulator.

Deliverable: Simulated pick-and-place system.

## Laboratory 13 — Multi-Robot Coordination

**Objective:** Coordinate several mobile robots.

Tasks:

- Create multiple simulated robots.
- Assign different tasks.
- Implement task allocation.
- Avoid inter-robot collisions.
- Coordinate shared exploration.
- Compare centralized and decentralized approaches.

Deliverable: Multi-robot simulation.

## Laboratory 14 — Embedded Robot Controller

**Objective:** Integrate a microcontroller with robot hardware.

Tasks:

- Read encoder values.
- Acquire IMU data.
- Generate PWM motor commands.
- Implement a velocity controller.
- Add communication with a high-level computer.
- Implement watchdog and fault handling.

Tools:

- STM32 or ESP32.
- C/C++.
- RTOS where appropriate.
- Logic analyzer or oscilloscope.

Deliverable: Low-level motor control subsystem.

## Laboratory 15 — Integrated Autonomous Robot

**Objective:** Build a complete autonomous mobile robot.

Subsystems:

- Mechanical chassis.
- Motor drivers.
- Encoder feedback.
- IMU.
- LiDAR or depth camera.
- Embedded controller.
- ROS 2 computer.
- Localization.
- Mapping.
- Navigation.
- Obstacle avoidance.
- Safety monitoring.

Deliverable: An autonomous robot that can map an environment and navigate to a specified destination under controlled conditions.

---

# 26.26 CAPSTONE PROJECTS

## Project A — Autonomous Indoor Delivery Robot

Capabilities:

- Indoor mapping.
- Localization.
- Autonomous navigation.
- Obstacle avoidance.
- Destination selection.
- Battery monitoring.
- Mission reporting.

Architecture:

```text
USER INTERFACE
      |
      v
MISSION MANAGER
      |
      v
ROS 2 NAVIGATION
      |
      +------> LOCALIZATION
      |
      +------> PLANNING
      |
      +------> PERCEPTION
      |
      v
MOTOR CONTROLLER
      |
      v
MOBILE ROBOT
```

## Project B — Robotic Arm with Visual Grasping

Capabilities:

- Camera-based object detection.
- Coordinate transformation.
- Object pose estimation.
- Inverse kinematics.
- Motion planning.
- Grasp execution.
- Placement verification.

Key learning areas:

- Computer vision.
- Calibration.
- Manipulator kinematics.
- ROS 2.
- MoveIt 2.
- Motion control.

## Project C — Autonomous Drone

Capabilities:

- IMU-based state estimation.
- Flight stabilization.
- Visual or GPS-based navigation.
- Obstacle detection.
- Trajectory planning.
- Battery-aware mission control.

Important considerations:

- Propulsion reliability.
- Flight-controller safety.
- Geofencing.
- Fail-safe behavior.
- Applicable aviation rules.

## Project D — Smart Agriculture Robot

Capabilities:

- Crop-row navigation.
- Plant detection.
- Soil sensing.
- Autonomous monitoring.
- Targeted operations.
- Data collection.

Potential integrations:

- Computer vision.
- IoT.
- Edge AI.
- GPS.
- Robotics middleware.
- Cloud dashboards.

## Project E — Multi-Agent Energy Management

A set of autonomous agents coordinates distributed energy resources.

Agents may control:

- PV systems.
- Batteries.
- Loads.
- Charging systems.
- Building energy management.

Objectives:

- Reduce energy cost.
- Balance demand.
- Improve renewable-energy utilization.
- Respect power constraints.
- Coordinate distributed decisions.

This connects robotics and autonomous systems with cyber-physical control, optimization, and multi-agent reinforcement learning.

---

# 26.27 RESEARCH DIRECTIONS AND ADVANCED ROBOTICS

## Embodied AI

Embodied AI studies intelligent systems that learn and act through physical or simulated embodiment.

Important ideas:

- Perception-action loops.
- Sensorimotor learning.
- Grounded representations.
- Physical interaction.
- Learning from demonstrations.
- Generalization across environments.

## Foundation Models for Robotics

Research explores using large pretrained models to support:

- Visual understanding.
- Language-conditioned tasks.
- Task planning.
- Robot instruction following.
- Manipulation.
- Navigation.

Challenges include:

- Physical grounding.
- Hallucinated actions.
- Uncertain world models.
- Latency.
- Data requirements.
- Safety verification.

## Vision-Language-Action Models

These models connect visual observations and language instructions to robot actions.

A simplified architecture:

```text
CAMERA INPUT
     |
     v
VISION ENCODER
     |
     +--------+
              |
LANGUAGE ---> MULTIMODAL MODEL
              |
              v
          ACTION MODEL
              |
              v
       ROBOT CONTROLLER
```

A high-level model should generally issue goals or bounded commands to a lower-level controller rather than directly bypassing safety-critical control.

## Soft Robotics

Soft robotics uses compliant materials and flexible structures.

Applications:

- Medical robotics.
- Grasping delicate objects.
- Wearable robotics.
- Human-robot interaction.

Research challenges:

- Modeling deformation.
- Sensing.
- Actuation.
- Control.
- Durability.

## Bio-Inspired Robotics

Uses principles from biological organisms.

Examples:

- Legged locomotion.
- Fish-like underwater robots.
- Insect-inspired robots.
- Soft grippers.
- Neural control models.

## Neuromorphic Robotics

Uses event-driven or brain-inspired computation.

Potential advantages:

- Low power consumption.
- Event-based sensing.
- Efficient processing of temporal information.

## Swarm Intelligence

Studies collective behavior arising from many interacting agents.

Applications:

- Distributed search.
- Cooperative exploration.
- Environmental monitoring.
- Large-scale logistics.

## Autonomous Scientific Discovery

Robots can conduct experiments, observe results, and adapt future experiments.

Applications:

- Materials science.
- Chemistry.
- Biological experimentation.
- Laboratory automation.
- Environmental research.

## Open Research Problems

- General-purpose manipulation.
- Robust long-term autonomy.
- Safe learning in physical environments.
- Reliable human-robot collaboration.
- Open-world perception.
- Multi-robot communication.
- Energy-efficient autonomy.
- Formal verification of learned behavior.
- Sim-to-real generalization.
- Explainable autonomous decisions.

---

# 26.28 CONNECTIONS TO OTHER COMPUTER SCIENCE DOMAINS

Robotics integrates nearly every major computer science and engineering discipline.

| CSE Topic | Robotics Connection |
|---|---|
| Mathematics | Geometry, calculus, probability, optimization |
| Data Structures | Maps, graphs, trees, spatial indexes |
| Algorithms | Search, planning, estimation |
| Programming | Firmware, middleware, control software |
| Operating Systems | Scheduling, concurrency, drivers |
| Networking | Robot communication and distributed control |
| Distributed Systems | Multi-robot coordination |
| Databases | Sensor logs, maps, telemetry |
| Security | Secure communication and control |
| AI | Perception, planning, learning |
| Data Science | Sensor analytics and system evaluation |
| Cloud Computing | Fleet management and remote analytics |
| Edge Computing | On-device perception and control |
| Embedded Systems | Hardware interfaces and real-time control |
| Signal Processing | Sensor filtering and estimation |
| Game Theory | Multi-agent coordination and competition |
| Operations Research | Scheduling and resource optimization |

## Robotics and Cyber-Physical Systems

A robot is a cyber-physical system because computation interacts with physical processes through sensors and actuators.

```text
       CYBER SYSTEM
  Algorithms, Software, AI
             |
             v
        CONTROLLER
             |
             v
          ACTUATORS
             |
             v
       PHYSICAL SYSTEM
             |
             v
           SENSORS
             |
             +----------> CYBER SYSTEM
```

This relationship also appears in:

- Smart grids.
- Industrial automation.
- Medical devices.
- Autonomous vehicles.
- Smart buildings.
- IoT infrastructure.

---

# 26.29 MASTERY CHECKLIST

## Foundations

- [ ] Explain what robotics and autonomous systems are.
- [ ] Identify mechanical, electrical, computational, and software components.
- [ ] Understand degrees of freedom and robot configurations.
- [ ] Distinguish autonomy from automation and teleoperation.

## Mathematics and Kinematics

- [ ] Work with vectors and matrices.
- [ ] Explain coordinate frames and homogeneous transformations.
- [ ] Understand Euler angles, rotation matrices, and quaternions.
- [ ] Derive forward kinematics.
- [ ] Understand analytical and numerical inverse kinematics.
- [ ] Explain Jacobians and singularities.
- [ ] Understand robot dynamics.

## Sensors and Control

- [ ] Compare common sensors and actuators.
- [ ] Explain sensor calibration and measurement uncertainty.
- [ ] Implement PID control.
- [ ] Understand state-space models.
- [ ] Explain stability and feedback.
- [ ] Understand MPC and advanced control methods.

## Embedded Robotics

- [ ] Understand microcontroller architecture.
- [ ] Work with PWM, ADC, encoders, and motor drivers.
- [ ] Understand UART, SPI, I²C, CAN, and Ethernet.
- [ ] Explain RTOS scheduling and deadlines.
- [ ] Understand HIL testing.

## Localization and Autonomy

- [ ] Understand odometry and localization.
- [ ] Explain Kalman and particle filters.
- [ ] Understand mapping representations.
- [ ] Explain SLAM and loop closure.
- [ ] Understand computer vision for robotics.
- [ ] Distinguish path planning from trajectory planning.
- [ ] Explain global and local navigation.
- [ ] Understand costmaps and obstacle avoidance.

## ROS 2 and Simulation

- [ ] Understand ROS 2 nodes, topics, services, and actions.
- [ ] Understand QoS and executors.
- [ ] Work with TF2 and URDF.
- [ ] Use RViz 2 and rosbag2.
- [ ] Build a simulated robot.
- [ ] Understand sim-to-real transfer.

## Advanced Robotics

- [ ] Understand reinforcement learning for control.
- [ ] Explain multi-agent and swarm robotics.
- [ ] Understand autonomous vehicle architecture.
- [ ] Explain industrial robotics.
- [ ] Understand human-robot interaction.
- [ ] Identify safety and cybersecurity risks.
- [ ] Design a modular robotics architecture.

---

# 26.30 QUICK REVISION

| Concept | Central Idea | Recall Cue |
|---|---|---|
| Robotics | Physical machines with sensing and action | Sense and act |
| DoF | Independent configuration variables | Independent motion |
| Coordinate frame | Spatial reference system | Where is it? |
| Homogeneous transform | Rotation plus translation | Frame conversion |
| Forward kinematics | Joint positions to end-effector pose | Joints → pose |
| Inverse kinematics | Desired pose to joint positions | Pose → joints |
| Jacobian | Maps joint velocity to Cartesian velocity | Velocity mapping |
| Singularity | Loss of Jacobian rank | Lost motion direction |
| Dynamics | Forces and motion | Why it moves |
| PID | Feedback control | P + I + D |
| MPC | Repeated predictive optimization | Predict and control |
| IMU | Accelerometer and gyroscope measurements | Inertial sensing |
| Sensor fusion | Combines sensor information | Better state estimate |
| Odometry | Estimates movement | Motion accumulation |
| Localization | Estimates robot pose | Where am I? |
| Mapping | Represents environment | What is around me? |
| SLAM | Joint localization and mapping | Locate and map |
| Computer vision | Extracts meaning from images | Visual perception |
| A* | Heuristic graph search | Cost + heuristic |
| RRT | Sampling-based planning | Explore configuration space |
| Costmap | Spatial representation of movement cost | Where is it safe? |
| ROS 2 | Robotics middleware ecosystem | Connect robot software |
| URDF | Robot model description | Links and joints |
| Nav2 | ROS 2 navigation framework | Mobile navigation |
| MoveIt 2 | Manipulation planning framework | Robotic arms |
| Simulation | Virtual robot testing | Test before hardware |
| Sim-to-real | Transfer from simulation to reality | Reality gap |
| RL | Learning through interaction | Reward-driven learning |
| MARL | Multiple learning agents | Multi-agent behavior |
| HRI | Human-robot interaction | Human collaboration |
| Functional safety | Safety-related system behavior | Prevent harm |
| FMEA | Failure analysis | What can fail? |
| Digital twin | Connected digital representation | Physical-digital link |

---

# 26.31 FINAL CONCEPTUAL SUMMARY

Robotics is the engineering discipline of connecting computation to the physical world.

Its essential pipeline is:

```text
PHYSICAL ENVIRONMENT
        |
        v
      SENSING
        |
        v
    PERCEPTION
        |
        v
   STATE ESTIMATION
        |
        v
      PLANNING
        |
        v
      CONTROL
        |
        v
     ACTUATION
        |
        v
PHYSICAL ENVIRONMENT
```

The most important conceptual distinction is that a robot must do more than calculate an answer. It must execute actions in a physical environment where uncertainty, timing, mechanical constraints, and safety matter.

A robust autonomous robot therefore requires:

1. A reliable physical platform.
2. Accurate sensing and calibration.
3. Correct spatial and mathematical models.
4. Reliable state estimation.
5. Feasible planning.
6. Stable control.
7. Real-time execution.
8. Fault detection and safety mechanisms.
9. Secure communication and software.
10. Continuous testing and validation.

The field is moving toward increasingly intelligent, adaptive, collaborative, and general-purpose robotic systems. However, reliable autonomy still depends on sound engineering fundamentals: geometry, mechanics, estimation, control, embedded computing, and safety.

---

# 26.32 TRANSITION TO THE NEXT TOPIC

# 27 · EMBEDDED & REAL-TIME SYSTEMS

Robotics demonstrates how software interacts with physical systems. Embedded and real-time systems explore the computing foundations that make such interactions possible.

The next topic will examine:

- Embedded systems foundations.
- Microcontroller and microprocessor architecture.
- Memory-mapped I/O.
- GPIO, ADC, DAC, PWM, timers, and interrupts.
- Embedded C and C++.
- Rust for embedded development.
- Device drivers and hardware abstraction.
- RTOS architecture.
- Task scheduling and synchronization.
- Real-time scheduling theory.
- Worst-case execution time.
- Interrupt latency and jitter.
- DMA and peripheral communication.
- UART, SPI, I²C, CAN, USB, and Ethernet.
- Embedded Linux.
- Bootloaders and firmware updates.
- Power management.
- Watchdogs and fault recovery.
- Functional safety and reliability.
- Embedded cybersecurity.
- IoT and edge computing.
- Hardware-in-the-loop testing.
- Practical embedded and real-time projects.

**Connection:** Robotics applies computation to physical movement and autonomy; embedded and real-time systems provide the low-level computing, hardware interfaces, deterministic execution, and resource management required to make those systems operate reliably.

