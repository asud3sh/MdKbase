# 19 · GRAPHICS & SIGNAL PROCESSING

Computer Graphics and Signal Processing are foundational areas of computer science, mathematics, and engineering concerned with representing, transforming, analyzing, synthesizing, and displaying visual and physical information.

**Computer Graphics** focuses on generating, manipulating, and rendering images, animations, and interactive visual environments.

**Signal Processing** focuses on representing, analyzing, transforming, filtering, and reconstructing signals such as audio, images, video, sensor measurements, and communication waveforms.

Together, they support:

- Computer-aided design (CAD)
- 2D and 3D graphics
- Animation and visual effects
- Game engines
- Scientific visualization
- Digital photography
- Audio and video processing
- Medical imaging
- Robotics and autonomous systems
- Computer vision
- Augmented and virtual reality
- Embedded signal-processing systems
- Machine learning and generative media

## Knowledge Map

```text
              GRAPHICS & SIGNAL PROCESSING
                            |
             +--------------+--------------+
             |                             |
       COMPUTER GRAPHICS              SIGNAL PROCESSING
             |                             |
      +------+------+               +------+------+
      |      |      |               |      |      |
     2D     3D   Rendering         DSP    Audio   Image
      |      |      |               |      |      |
   Geometry Modeling Shaders      Fourier Filters Video
      |      |      |               |      |      |
      +------+------+               +------+------+
             |                             |
       GPU COMPUTING                 SIGNAL ANALYSIS
             |                             |
      +------+------+               +------+------+
      |      |      |               |      |      |
   Raster  Ray   Animation       Sampling Compression
   Graphics Tracing Simulation   Quantization Reconstruction
      |      |      |               |      |      |
      +------+------+               +------+------+
             |                             |
             +--------------+--------------+
                            |
                 INTERACTIVE AND SCIENTIFIC
                       APPLICATIONS
                            |
            +---------------+----------------+
            |               |                |
          Games          Robotics         Imaging
            |               |                |
           AR/VR          Sensors          Medical
            |               |                |
            +---------------+----------------+
```

---

## 19.1 Mathematical Foundations for Graphics and Signal Processing

Graphics and signal processing rely on linear algebra, geometry, calculus, probability, numerical methods, and discrete mathematics.

### 19.1.1 Scalars, Vectors, and Matrices

**Scalar:** A single numerical value.

**Vector:** An ordered collection of numerical components representing quantities such as position, direction, velocity, or color.

A 3D vector:

\[
\mathbf{v}=
\begin{bmatrix}
x\\y\\z
\end{bmatrix}
\]

**Matrix:** A rectangular arrangement of values used to represent transformations, systems of equations, and linear operations.

\[
A=
\begin{bmatrix}
a_{11}&a_{12}\\
a_{21}&a_{22}
\end{bmatrix}
\]

### Vector Operations

**Addition:**

\[
\mathbf{a}+\mathbf{b}=
\begin{bmatrix}
a_x+b_x\\
a_y+b_y\\
a_z+b_z
\end{bmatrix}
\]

**Scalar multiplication:**

\[
k\mathbf{a}=
\begin{bmatrix}
ka_x\\ka_y\\ka_z
\end{bmatrix}
\]

**Dot product:**

\[
\mathbf{a}\cdot\mathbf{b}
=a_xb_x+a_yb_y+a_zb_z
\]

Also:

\[
\mathbf{a}\cdot\mathbf{b}
=\|\mathbf{a}\|\|\mathbf{b}\|\cos\theta
\]

Applications:

- Measuring directional similarity
- Calculating lighting intensity
- Determining angles
- Projecting vectors

**Cross product:**

\[
\mathbf{a}\times\mathbf{b}=
\begin{bmatrix}
a_yb_z-a_zb_y\\
a_zb_x-a_xb_z\\
a_xb_y-a_yb_x
\end{bmatrix}
\]

Applications:

- Surface normal calculation
- Determining perpendicular directions
- Computing torque
- Constructing coordinate frames

### Vector Norms

**Euclidean norm:**

\[
\|\mathbf{x}\|_2=\sqrt{\sum_i x_i^2}
\]

**Manhattan norm:**

\[
\|\mathbf{x}\|_1=\sum_i|x_i|
\]

**Infinity norm:**

\[
\|\mathbf{x}\|_\infty=\max_i|x_i|
\]

### 19.1.2 Coordinate Systems

A coordinate system defines how positions and directions are represented.

Common coordinate systems:

- Cartesian coordinates
- Polar coordinates
- Cylindrical coordinates
- Spherical coordinates
- Homogeneous coordinates

#### Cartesian Coordinates

2D:

\[
P=(x,y)
\]

3D:

\[
P=(x,y,z)
\]

#### Polar Coordinates

\[
x=r\cos\theta
\]

\[
y=r\sin\theta
\]

Where:

- \(r\): Distance from origin
- \(\theta\): Angular position

#### Cylindrical Coordinates

\[
x=r\cos\theta,\quad
y=r\sin\theta,\quad
z=z
\]

#### Spherical Coordinates

One common convention:

\[
x=r\sin\theta\cos\phi
\]

\[
y=r\sin\theta\sin\phi
\]

\[
z=r\cos\theta
\]

Conventions differ regarding which angle represents elevation or inclination.

### 19.1.3 Homogeneous Coordinates

Homogeneous coordinates represent geometric transformations using matrices, including translation.

A 2D point:

\[
P=
\begin{bmatrix}
x\\y\\1
\end{bmatrix}
\]

A 3D point:

\[
P=
\begin{bmatrix}
x\\y\\z\\1
\end{bmatrix}
\]

A 3D direction vector commonly uses \(w=0\), while a position uses \(w=1\).

This distinction allows translation to affect positions but not free direction vectors.

### 19.1.4 Matrix Operations

Important operations:

- Matrix addition
- Matrix multiplication
- Transpose
- Determinant
- Inverse
- Eigenvalues
- Eigenvectors

**Matrix multiplication:**

\[
C=AB
\]

Each element of \(C\) is the dot product of a row of \(A\) with a column of \(B\).

Matrix multiplication is generally not commutative:

\[
AB\neq BA
\]

This matters in graphics because transformation order changes the result.

### 19.1.5 Linear Transformations

A linear transformation maps vectors through matrix multiplication:

\[
\mathbf{y}=A\mathbf{x}
\]

Common transformations:

- Scaling
- Rotation
- Reflection
- Shearing
- Projection

Translation is an affine transformation rather than a linear transformation in ordinary Cartesian coordinates; homogeneous coordinates allow it to be represented with matrix multiplication.

### 19.1.6 Trigonometry

Trigonometry is essential for rotations, projections, animation, and periodic signals.

Important relationships:

\[
\sin^2\theta+\cos^2\theta=1
\]

\[
\tan\theta=\frac{\sin\theta}{\cos\theta}
\]

Angular conversion:

\[
180^\circ=\pi\text{ radians}
\]

Applications:

- Camera orientation
- Object rotation
- Waveform analysis
- Oscillation
- Spatial positioning

### 19.1.7 Calculus

Calculus describes continuous change.

**Derivative:**

\[
f'(x)=\frac{df}{dx}
\]

Applications:

- Velocity from position
- Acceleration from velocity
- Gradient-based optimization
- Shading and surface analysis

**Integral:**

\[
\int_a^b f(x)\,dx
\]

Applications:

- Accumulated signal energy
- Area and volume
- Continuous signal reconstruction
- Physical simulation

### 19.1.8 Complex Numbers

A complex number is:

\[
z=a+jb
\]

Where \(j^2=-1\).

In polar form:

\[
z=re^{j\theta}
\]

Complex numbers are central to Fourier analysis, frequency-domain signal processing, electrical engineering, and wave analysis.

Euler's formula:

\[
e^{j\theta}=\cos\theta+j\sin\theta
\]

It connects complex exponentials with sinusoidal signals.

### 19.1.9 Probability and Statistics

Signal processing often deals with uncertain, noisy, or incomplete measurements.

Important concepts:

- Random variables
- Probability distributions
- Mean and variance
- Covariance
- Correlation
- Gaussian noise
- Bayesian estimation
- Maximum likelihood estimation

**Mean:**

\[
\mu=\frac{1}{N}\sum_{i=1}^{N}x_i
\]

**Variance:**

\[
\sigma^2=\frac{1}{N}\sum_{i=1}^{N}(x_i-\mu)^2
\]

**Covariance:**

\[
Cov(X,Y)=E[(X-\mu_X)(Y-\mu_Y)]
\]

These concepts are used in filtering, noise modeling, image enhancement, and sensor fusion.

### 19.1.10 Numerical Methods

Numerical methods approximate mathematical operations using finite computational precision.

Important topics:

- Floating-point representation
- Numerical stability
- Error propagation
- Interpolation
- Numerical integration
- Iterative optimization
- Matrix decomposition
- Approximation methods

**Floating-point precision:** Computer arithmetic has finite precision, so mathematically equivalent expressions may produce slightly different numerical results.

**Recall:** Graphics depends heavily on geometry and linear algebra. Signal processing depends heavily on calculus, complex numbers, probability, and numerical analysis. Both share matrix computation and numerical methods.

---

## 19.2 Computer Graphics Foundations

### 19.2.1 Computer Graphics

**Definition:** Computer Graphics is the field concerned with generating, manipulating, representing, and displaying visual information using computational systems.

Two broad categories:

| Category | Description |
|---|---|
| 2D graphics | Represents objects in two-dimensional space |
| 3D graphics | Represents objects in three-dimensional space and projects them onto a display |

Other classifications:

- Raster graphics
- Vector graphics
- Interactive graphics
- Scientific graphics
- Real-time graphics
- Offline rendering
- Procedural graphics

### 19.2.2 Graphics Pipeline

The graphics pipeline transforms geometric descriptions into pixels.

```text
       Object / Scene Data
               |
               v
       Vertex Processing
               |
               v
       Primitive Assembly
               |
               v
          Clipping
               |
               v
         Rasterization
               |
               v
       Fragment Processing
               |
               v
       Depth / Stencil Tests
               |
               v
       Blending and Output
               |
               v
          Framebuffer
               |
               v
             Display
```

#### Major Stages

**Vertex Processing:** Transforms vertex positions and associated attributes.

**Primitive Assembly:** Groups vertices into points, lines, and triangles.

**Clipping:** Removes or clips geometry outside the visible region.

**Rasterization:** Converts geometric primitives into fragments.

**Fragment Processing:** Determines fragment color and other outputs.

**Depth Testing:** Determines which fragments are visible based on depth.

**Blending:** Combines fragment outputs with existing framebuffer values.

### 19.2.3 Raster Graphics

Raster graphics represent images as grids of pixels.

An image can be represented as:

\[
I(x,y)=\text{Pixel value at position }(x,y)
\]

Properties:

- Width
- Height
- Color depth
- Resolution
- Channel count
- Pixel density

Common formats:

- PNG
- JPEG
- BMP
- TIFF
- WebP
- AVIF

**Advantages:**

- Natural representation of photographs
- Direct pixel manipulation
- Suitable for image processing

**Limitations:**

- Scaling can introduce artifacts.
- Resolution is fixed unless resampled.
- High-resolution images require more memory.

### 19.2.4 Vector Graphics

Vector graphics represent images using mathematical descriptions of shapes.

Examples:

- Lines
- Curves
- Paths
- Polygons
- Text
- Gradients

Common formats:

- SVG
- EPS
- PDF
- AI

**Advantages:**

- Resolution-independent scaling
- Compact representation for many illustrations
- Editable geometric structure

**Limitations:**

- Complex photographic content is often inefficient.
- Rendering requires converting geometric descriptions into pixels.

### 19.2.5 Pixel and Color Representation

A pixel stores a visual sample.

An RGB pixel contains:

\[
Pixel=(R,G,B)
\]

For 8-bit channels:

\[
R,G,B\in[0,255]
\]

An RGBA pixel adds an alpha channel:

\[
Pixel=(R,G,B,A)
\]

**Alpha:** Represents opacity or coverage, depending on the representation.

### Color Models

| Model | Components | Typical use |
|---|---|---|
| RGB | Red, Green, Blue | Displays and digital images |
| RGBA | RGB plus Alpha | Transparency |
| CMYK | Cyan, Magenta, Yellow, Black | Print |
| HSV | Hue, Saturation, Value | Color selection and analysis |
| HSL | Hue, Saturation, Lightness | Color manipulation |
| CIE XYZ | Tristimulus values | Colorimetric representation |
| CIELAB | L*, a*, b* | Perceptual color comparison |

### 19.2.6 Color Spaces and Gamma

A color space defines how numerical values correspond to colors.

Examples:

- sRGB
- Display P3
- Adobe RGB
- Rec. 709
- Rec. 2020

**Gamma encoding:** A nonlinear encoding used in many display and image workflows.

Most ordinary image color values should not be treated as directly proportional to physical light intensity.

For physically meaningful lighting calculations, values are often converted to linear-light representations before operations such as blending and shading.

### 19.2.7 Alpha Compositing

Alpha compositing combines foreground and background colors.

For a foreground color \(C_f\), background color \(C_b\), and foreground alpha \(\alpha_f\):

\[
C_{out}=\alpha_fC_f+(1-\alpha_f)C_b
\]

This simplified equation assumes compatible color representations and opaque background.

Premultiplied alpha stores color channels already multiplied by alpha, often improving filtering and compositing behavior.

### 19.2.8 Image Resolution and Aspect Ratio

**Resolution:** Number of pixels in an image.

**Aspect ratio:**

\[
AR=\frac{Width}{Height}
\]

Examples:

- 1:1
- 4:3
- 16:9
- 21:9

Resolution and physical display size are different properties.

**Recall:** Raster graphics are pixel-based; vector graphics are geometry-based. Color models, alpha compositing, and color spaces determine how visual data is represented and displayed.

---

## 19.3 2D Graphics and Geometric Transformations

### 19.3.1 2D Geometry

2D graphics represent objects in a plane.

Basic primitives:

- Points
- Lines
- Line segments
- Circles
- Ellipses
- Triangles
- Polygons
- Bézier curves
- Splines

### 19.3.2 Translation

Moves an object without changing its orientation or size.

\[
x'=x+t_x
\]

\[
y'=y+t_y
\]

Homogeneous transformation:

\[
T=
\begin{bmatrix}
1&0&t_x\\
0&1&t_y\\
0&0&1
\end{bmatrix}
\]

### 19.3.3 Scaling

Changes object size.

\[
x'=s_xx
\]

\[
y'=s_yy
\]

Matrix:

\[
S=
\begin{bmatrix}
s_x&0&0\\
0&s_y&0\\
0&0&1
\end{bmatrix}
\]

Uniform scaling uses:

\[
s_x=s_y
\]

Non-uniform scaling uses different scale factors.

### 19.3.4 Rotation

Rotates an object around the origin.

\[
x'=x\cos\theta-y\sin\theta
\]

\[
y'=x\sin\theta+y\cos\theta
\]

Matrix:

\[
R(\theta)=
\begin{bmatrix}
\cos\theta&-\sin\theta&0\\
\sin\theta&\cos\theta&0\\
0&0&1
\end{bmatrix}
\]

Positive rotation is counterclockwise in the usual Cartesian convention. Screen coordinate systems may use a downward-positive vertical axis, changing the apparent direction.

### 19.3.5 Reflection

Reflection creates a mirrored representation.

Reflection across the x-axis:

\[
R_x=
\begin{bmatrix}
1&0&0\\
0&-1&0\\
0&0&1
\end{bmatrix}
\]

Reflection across the y-axis:

\[
R_y=
\begin{bmatrix}
-1&0&0\\
0&1&0\\
0&0&1
\end{bmatrix}
\]

### 19.3.6 Shearing

Shearing shifts one coordinate proportionally to another.

\[
x'=x+sh_xy
\]

\[
y'=y+sh_yx
\]

Matrix:

\[
H=
\begin{bmatrix}
1&sh_x&0\\
sh_y&1&0\\
0&0&1
\end{bmatrix}
\]

### 19.3.7 Composite Transformations

Multiple transformations can be combined by matrix multiplication.

\[
P'=T R S P
\]

With column vectors, the rightmost transformation is applied first.

Therefore:

\[
TRSP
\]

means scaling, then rotation, then translation.

Transformation order matters because matrix multiplication is not generally commutative.

### 19.3.8 Rotation Around an Arbitrary Point

To rotate around point \((p_x,p_y)\):

1. Translate the point to the origin.
2. Apply rotation.
3. Translate back.

\[
M=T(p_x,p_y)R(\theta)T(-p_x,-p_y)
\]

### 19.3.9 Coordinate Transformations

Graphics systems commonly use several coordinate spaces.

```text
       Model Space
            |
            v
        World Space
            |
            v
         View Space
            |
            v
       Clip Space
            |
            v
       NDC Space
            |
            v
       Screen Space
```

- Model space: Object-local coordinates.
- World space: Shared scene coordinates.
- View space: Coordinates relative to the camera.
- Clip space: Coordinates used for clipping.
- NDC: Normalized device coordinates.
- Screen space: Pixel coordinates.

### 19.3.10 Line Drawing Algorithms

#### DDA Algorithm

Digital Differential Analyzer incrementally computes pixels along a line.

It calculates coordinate increments based on the largest difference between endpoint coordinates.

#### Bresenham's Line Algorithm

Uses integer arithmetic and an error term to determine which pixels best approximate a mathematical line.

Advantages:

- Efficient
- Avoids repeated floating-point operations
- Suitable for raster displays

### 19.3.11 Circle Drawing

**Midpoint Circle Algorithm:** Uses symmetry and an incremental decision parameter to determine rasterized circle pixels.

A circle's symmetry reduces computation by calculating points in one region and reflecting them into other regions.

### 19.3.12 Polygon Filling

Polygon filling converts a polygon boundary into covered pixels.

Methods include:

- Scanline filling
- Edge table methods
- Winding number rule
- Even-odd rule

### 19.3.13 Clipping

Clipping removes parts of geometric objects outside a specified viewing region.

Algorithms:

| Algorithm | Purpose |
|---|---|
| Cohen-Sutherland | Line clipping |
| Liang-Barsky | Parametric line clipping |
| Cyrus-Beck | Line clipping against convex polygons |
| Sutherland-Hodgman | Polygon clipping |

**Recall:** 2D graphics relies on coordinate geometry, matrix transformations, rasterization, and clipping.

---

## 19.4 3D Graphics and Geometric Modeling

### 19.4.1 3D Geometry

3D graphics represents objects using three spatial coordinates.

\[
P=(x,y,z)
\]

Basic primitives:

- Points
- Lines
- Triangles
- Planes
- Cuboids
- Spheres
- Cylinders
- Cones
- Meshes

### 19.4.2 3D Transformations

#### Translation

\[
T=
\begin{bmatrix}
1&0&0&t_x\\
0&1&0&t_y\\
0&0&1&t_z\\
0&0&0&1
\end{bmatrix}
\]

#### Scaling

\[
S=
\begin{bmatrix}
s_x&0&0&0\\
0&s_y&0&0\\
0&0&s_z&0\\
0&0&0&1
\end{bmatrix}
\]

#### Rotation Around X-Axis

\[
R_x=
\begin{bmatrix}
1&0&0&0\\
0&\cos\theta&-\sin\theta&0\\
0&\sin\theta&\cos\theta&0\\
0&0&0&1
\end{bmatrix}
\]

#### Rotation Around Y-Axis

\[
R_y=
\begin{bmatrix}
\cos\theta&0&\sin\theta&0\\
0&1&0&0\\
-\sin\theta&0&\cos\theta&0\\
0&0&0&1
\end{bmatrix}
\]

#### Rotation Around Z-Axis

\[
R_z=
\begin{bmatrix}
\cos\theta&-\sin\theta&0&0\\
\sin\theta&\cos\theta&0&0\\
0&0&1&0\\
0&0&0&1
\end{bmatrix}
\]

### 19.4.3 Euler Angles

Euler angles represent 3D orientation using rotations around three axes.

Common conventions:

- XYZ
- XZY
- YXZ
- YZX
- ZXY
- ZYX

The order changes the result.

**Gimbal lock:** A loss of one rotational degree of freedom that can occur with certain Euler-angle configurations.

### 19.4.4 Quaternions

Quaternions represent 3D orientation using four components.

\[
q=w+xi+yj+zk
\]

They are useful for:

- 3D rotations
- Animation
- Camera orientation
- Robotics
- Interpolation

**Spherical Linear Interpolation (SLERP):** Interpolates between unit quaternions along a spherical path, commonly used for smooth rotational animation.

### 19.4.5 Mesh Modeling

A polygon mesh represents a 3D object using:

- Vertices
- Edges
- Faces

```text
          Vertex
            o
           / \
          /   \
       Edge   Edge
        /       \
       o---------o
           Face
```

Common mesh types:

- Triangle meshes
- Quad meshes
- Polygon meshes
- Manifold meshes
- Non-manifold meshes

### 19.4.6 Mesh Topology

Topology describes how mesh elements connect.

Important concepts:

- Vertex adjacency
- Edge adjacency
- Face adjacency
- Manifoldness
- Boundary edges
- Connected components
- Euler characteristic

For a closed convex polyhedron:

\[
V-E+F=2
\]

Where:

- \(V\): Number of vertices
- \(E\): Number of edges
- \(F\): Number of faces

This is a special case of Euler's formula for surfaces.

### 19.4.7 Surface Normals

A surface normal is perpendicular to a surface.

For triangle vertices \(A,B,C\):

\[
\mathbf{n}=(B-A)\times(C-A)
\]

A normalized normal:

\[
\hat{\mathbf{n}}=\frac{\mathbf{n}}{\|\mathbf{n}\|}
\]

Normals are essential for lighting and shading.

### 19.4.8 Parametric Surfaces

A parametric surface is described by two parameters:

\[
P(u,v)=
\begin{bmatrix}
x(u,v)\\
y(u,v)\\
z(u,v)
\end{bmatrix}
\]

Applications:

- CAD
- Product design
- Smooth surface modeling
- Animation
- Computational geometry

### 19.4.9 Bézier Curves

Bézier curves use control points to define smooth curves.

For a cubic Bézier curve:

\[
B(t)=(1-t)^3P_0+
3(1-t)^2tP_1+
3(1-t)t^2P_2+
t^3P_3
\]

Where \(t\in[0,1]\).

Properties:

- Begins at \(P_0\).
- Ends at \(P_3\).
- Control points influence the curve.
- Useful for paths and smooth shapes.

### 19.4.10 B-Splines and NURBS

**B-Splines:** Piecewise polynomial curves controlled by basis functions.

**NURBS:** Non-Uniform Rational B-Splines support rational curves and surfaces.

Applications:

- CAD
- Automotive design
- Industrial modeling
- Architectural modeling
- Precision geometric design

### 19.4.11 Constructive Solid Geometry

CSG constructs complex objects by combining simpler solids.

Operations:

- Union
- Intersection
- Difference

```text
       Solid A       Solid B
          |             |
          +------+------+
                 |
           Boolean Operation
                 |
                 v
           Resulting Solid
```

### 19.4.12 Procedural Modeling

Procedural modeling generates geometry using algorithms, rules, parameters, or node-based systems.

Examples:

- Terrain generation
- Building generation
- Vegetation
- City layouts
- Fractal geometry
- Parametric products

**Recall:** 3D graphics combines transformations, orientation mathematics, mesh topology, surface geometry, and procedural modeling.

---

## 19.5 Projection, Cameras, and Viewing

### 19.5.1 Projection

Projection maps 3D points onto a 2D image plane.

Two major categories:

- Orthographic projection
- Perspective projection

### 19.5.2 Orthographic Projection

Parallel projection rays remain parallel.

Properties:

- No perspective size reduction with distance.
- Parallel lines remain parallel under ordinary orthographic projection.
- Useful for engineering drawings and CAD.

A simplified projection onto the XY plane:

\[
P'=(x,y)
\]

### 19.5.3 Perspective Projection

Objects farther from the camera appear smaller.

A simplified pinhole-camera model:

\[
x'=f\frac{x}{z}
\]

\[
y'=f\frac{y}{z}
\]

Where \(f\) is focal length under the chosen coordinate convention.

### 19.5.4 Camera Model

A camera maps world coordinates into image coordinates.

A common pinhole camera equation:

\[
\tilde p=K[R|t]\tilde P
\]

Where:

- \(P\): 3D world point
- \(R\): Camera rotation
- \(t\): Camera translation
- \(K\): Intrinsic camera matrix
- \(p\): Projected image point

### Intrinsic Parameters

- Focal length
- Principal point
- Pixel scaling
- Skew, where applicable

### Extrinsic Parameters

Describe the camera's position and orientation relative to the world.

### 19.5.5 Field of View

Field of View (FOV) defines the angular extent visible through a camera.

Important types:

- Horizontal FOV
- Vertical FOV
- Diagonal FOV

FOV influences perspective and the amount of visible scene content.

### 19.5.6 View Frustum

The view frustum is the volume visible to a perspective camera.

```text
             Camera
                *
               / \
              /   \
             /     \
            /       \
           /         \
          /___________\
          Near Plane
               |
               |
          Far Plane
```

Objects outside the view frustum can be culled before rendering.

### 19.5.7 Camera Calibration

Camera calibration estimates intrinsic parameters and lens distortion.

Distortion types:

- Radial distortion
- Tangential distortion

Calibration is important for:

- Robotics
- Photogrammetry
- Stereo vision
- Augmented reality
- Measurement systems

### 19.5.8 Viewport Transformation

Converts normalized device coordinates into screen coordinates.

A simplified mapping for screen dimensions \(W,H\):

\[
x_s=\frac{x_{ndc}+1}{2}W
\]

\[
y_s=\frac{1-y_{ndc}}{2}H
\]

This assumes an NDC range of \([-1,1]\) and a screen coordinate system with downward-positive \(y\).

Graphics APIs can use different depth and coordinate conventions.

**Recall:** Projection turns 3D geometry into a 2D image. Camera matrices, view frustums, and calibration determine how the scene is observed.

---

## 19.6 Rendering, Lighting, and Shading

### 19.6.1 Rendering

Rendering is the process of converting a scene representation into an image.

Inputs may include:

- Geometry
- Materials
- Textures
- Lights
- Camera
- Environment
- Rendering settings

Outputs include:

- Color
- Depth
- Normals
- Motion vectors
- Shadow information

### 19.6.2 Rasterization

Rasterization converts geometric primitives into screen-space fragments.

Typical operations:

1. Transform vertices.
2. Assemble primitives.
3. Clip primitives.
4. Determine pixel coverage.
5. Interpolate attributes.
6. Evaluate fragment outputs.
7. Perform depth and blending operations.

Rasterization is widely used in real-time graphics because it can efficiently process large numbers of triangles.

### 19.6.3 Z-Buffering

The depth buffer stores depth information for visible fragments.

When a new fragment arrives:

- Compare its depth with the stored depth.
- Accept it if it is closer under the configured depth convention.
- Update the depth buffer when appropriate.

This resolves visibility between overlapping surfaces.

### 19.6.4 Back-Face Culling

Removes polygons facing away from the camera when they are not intended to be visible.

It can reduce unnecessary rendering work.

### 19.6.5 Lighting Models

Lighting models approximate how light interacts with surfaces.

#### Ambient Lighting

Represents simplified indirect background illumination.

#### Diffuse Reflection

Models light scattered approximately uniformly from a surface.

Lambertian diffuse term:

\[
I_d=k_d\max(0,\mathbf{n}\cdot\mathbf{l})
\]

Where:

- \(k_d\): Diffuse coefficient
- \(\mathbf{n}\): Surface normal
- \(\mathbf{l}\): Direction toward light

#### Specular Reflection

Models concentrated reflected light.

The Phong model uses:

\[
I_s=k_s\max(0,\mathbf{r}\cdot\mathbf{v})^n
\]

Where:

- \(k_s\): Specular coefficient
- \(\mathbf{r}\): Reflection direction
- \(\mathbf{v}\): Viewing direction
- \(n\): Shininess exponent

### 19.6.6 Phong Reflection Model

A simplified combined model:

\[
I=I_a+I_d+I_s
\]

It approximates ambient, diffuse, and specular contributions.

### 19.6.7 Shading Techniques

| Technique | Description |
|---|---|
| Flat shading | One normal per polygon |
| Gouraud shading | Interpolates vertex lighting |
| Phong shading | Interpolates normals and calculates lighting per fragment |
| Physically Based Rendering | Uses physically motivated material and lighting models |

### 19.6.8 Physically Based Rendering

PBR aims to produce consistent material appearance under different lighting conditions.

Important parameters:

- Base color
- Metallic
- Roughness
- Normal
- Ambient occlusion
- Emission
- Specular response

The rendering equation provides a general mathematical description of light transport:

\[
L_o(x,\omega_o)=L_e(x,\omega_o)+
\int_\Omega
f_r(x,\omega_i,\omega_o)
L_i(x,\omega_i)
(\mathbf{n}\cdot\omega_i)
d\omega_i
\]

Where:

- \(L_o\): Outgoing radiance
- \(L_e\): Emitted radiance
- \(f_r\): Bidirectional reflectance distribution function
- \(L_i\): Incoming radiance
- \(\omega_i\): Incoming direction
- \(\omega_o\): Outgoing direction

### 19.6.9 BRDF

A Bidirectional Reflectance Distribution Function describes how a surface reflects incoming light toward outgoing directions.

Important properties:

- Reciprocity
- Energy conservation
- Non-negativity

BRDFs are central to realistic material rendering.

### 19.6.10 Shadows

Shadows occur when an object blocks light.

Methods include:

- Shadow mapping
- Shadow volumes
- Ray-traced shadows
- Contact shadow approximations

### 19.6.11 Global Illumination

Global illumination models indirect light interactions.

It considers:

- Direct lighting
- Indirect lighting
- Interreflection
- Color bleeding
- Occlusion

Methods include:

- Path tracing
- Photon mapping
- Radiosity
- Light baking
- Approximate screen-space techniques

### 19.6.12 Ray Tracing

Ray tracing simulates light paths by tracing rays through a scene.

```text
        Camera
           |
           v
        Primary Ray
           |
           v
       Surface Hit
           |
      +----+----+
      |         |
   Shadow     Reflection
     Ray         Ray
      |           |
      v           v
   Light       Other Surface
```

Typical operations:

1. Generate a camera ray.
2. Find the nearest intersection.
3. Evaluate material properties.
4. Trace additional rays.
5. Accumulate light contributions.
6. Produce the final pixel.

### 19.6.13 Path Tracing

Path tracing estimates global illumination through stochastic light-path sampling.

It is physically motivated but computationally expensive.

Noise reduction techniques include:

- More samples
- Denoising
- Importance sampling
- Better sampling distributions
- Variance reduction

### 19.6.14 Rendering Optimization

Techniques:

- Frustum culling
- Occlusion culling
- Level of Detail (LOD)
- Instancing
- Batching
- Texture compression
- Mesh simplification
- Temporal upscaling
- Spatial upscaling
- GPU acceleration

**Recall:** Rendering converts a scene into pixels. Rasterization prioritizes efficient visibility and shading, while ray tracing and path tracing model light transport more explicitly.

---

## 19.7 Textures, Materials, and Surface Detail

### 19.7.1 Textures

A texture is image or structured data mapped onto a surface.

Common types:

- Color texture
- Normal map
- Height map
- Roughness map
- Metallic map
- Ambient occlusion map
- Opacity map
- Emission map

### 19.7.2 Texture Mapping

Texture mapping assigns texture coordinates to geometric surfaces.

UV coordinates:

\[
(u,v)\in[0,1]^2
\]

A 3D surface point is associated with a 2D texture location.

### 19.7.3 UV Unwrapping

UV unwrapping transforms a 3D surface into a 2D parameterization.

Challenges:

- Seams
- Stretching
- Distortion
- Overlapping UV islands
- Texture resolution allocation

### 19.7.4 Texture Filtering

Filtering determines how texture samples are combined during rendering.

Methods:

- Nearest-neighbor filtering
- Bilinear filtering
- Trilinear filtering
- Anisotropic filtering

### 19.7.5 Mipmapping

Mipmaps are precomputed lower-resolution versions of a texture.

Benefits:

- Reduced aliasing
- Improved cache behavior
- Better distant-texture quality

### 19.7.6 Normal Mapping

Normal maps encode surface-normal variations without requiring additional geometric detail.

They create the appearance of small-scale surface features.

### 19.7.7 Bump and Displacement Mapping

**Bump mapping:** Modifies apparent surface orientation.

**Displacement mapping:** Alters actual geometric surface positions.

### 19.7.8 Procedural Textures

Generated through mathematical functions rather than stored images.

Examples:

- Perlin noise
- Simplex noise
- Worley noise
- Fractal patterns
- Cellular textures

Applications:

- Terrain
- Clouds
- Materials
- Wood and stone patterns
- Procedural environments

**Recall:** Textures add surface information. Materials define how surfaces interact with light. Mapping and filtering determine how these details appear during rendering.

---

## 19.8 Animation and Physical Simulation

### 19.8.1 Computer Animation

Animation creates the perception of motion through changes in visual state over time.

Common approaches:

- Keyframe animation
- Procedural animation
- Skeletal animation
- Motion capture
- Physics-based animation
- Blend-shape animation

### 19.8.2 Keyframe Animation

A keyframe specifies an object's state at a particular time.

Intermediate frames are generated through interpolation.

```text
Time ------------------------------------------------>

Frame 1          Frame 2          Frame 3
  |                 |                 |
Object A          Object B          Object C
  \________________|________________/
             Interpolation
```

### 19.8.3 Interpolation

**Linear interpolation:**

\[
Lerp(a,b,t)=a+(b-a)t
\]

Where \(t\in[0,1]\).

Applications:

- Position
- Color
- Scale
- Animation parameters

Other interpolation methods:

- Cubic interpolation
- Hermite interpolation
- Catmull-Rom splines
- Bézier interpolation
- Spherical linear interpolation

### 19.8.4 Skeletal Animation

Skeletal animation uses a hierarchy of bones and transformations to animate a mesh.

```text
           Root
             |
          Spine
          /   \
       Arm     Neck
        |       |
       Hand    Head
```

Important concepts:

- Bone hierarchy
- Joint transforms
- Skinning weights
- Bind pose
- Skeleton
- Inverse kinematics

### 19.8.5 Skinning

Skinning deforms a mesh according to bone transformations.

Linear Blend Skinning combines transformations weighted by vertex influence.

\[
v'=\sum_i w_iT_iv
\]

Where:

- \(v\): Original vertex
- \(T_i\): Bone transformation
- \(w_i\): Influence weight

Usually:

\[
\sum_iw_i=1
\]

### 19.8.6 Inverse Kinematics

Inverse Kinematics (IK) calculates joint configurations that place an end effector at a target position.

Applications:

- Character animation
- Robot arms
- Manipulators
- Motion planning

### 19.8.7 Physics-Based Simulation

Simulates physical behavior through mathematical models.

Common systems:

- Rigid-body dynamics
- Soft-body dynamics
- Fluid simulation
- Cloth simulation
- Particle systems
- Collision detection

### 19.8.8 Newtonian Mechanics

**Position:**

\[
\mathbf{x}(t)
\]

**Velocity:**

\[
\mathbf{v}=\frac{d\mathbf{x}}{dt}
\]

**Acceleration:**

\[
\mathbf{a}=\frac{d\mathbf{v}}{dt}
\]

**Newton's Second Law:**

\[
\mathbf{F}=m\mathbf{a}
\]

### 19.8.9 Collision Detection

Determines whether objects intersect or approach contact.

Methods:

- Bounding boxes
- Bounding spheres
- Separating Axis Theorem
- Spatial partitioning
- Broad-phase detection
- Narrow-phase detection

### 19.8.10 Numerical Integration

Simulation systems approximate continuous motion over discrete time steps.

**Explicit Euler:**

\[
v_{t+\Delta t}=v_t+a_t\Delta t
\]

\[
x_{t+\Delta t}=x_t+v_t\Delta t
\]

**Semi-Implicit Euler:**

\[
v_{t+\Delta t}=v_t+a_t\Delta t
\]

\[
x_{t+\Delta t}=x_t+v_{t+\Delta t}\Delta t
\]

Other methods:

- Verlet integration
- Runge-Kutta methods
- Symplectic integrators

The appropriate method depends on accuracy, stability, and computational cost.

**Recall:** Animation controls visual change over time. Physical simulation models motion through forces, constraints, collision detection, and numerical integration.

---

## 19.9 Graphics APIs, GPU Computing, and Shaders

### 19.9.1 Graphics Processing Unit

A GPU is a massively parallel processor designed to execute many operations concurrently.

Common applications:

- Graphics rendering
- Neural network training
- Signal processing
- Scientific computing
- Image processing
- Simulation

### CPU vs GPU

| Dimension | CPU | GPU |
|---|---|---|
| Design | General-purpose processing | Highly parallel processing |
| Core structure | Fewer complex cores | Many simpler processing units |
| Strength | Control flow and serial tasks | Data-parallel workloads |
| Typical role | Application orchestration | Parallel computation |

### 19.9.2 Graphics APIs

Graphics APIs provide standardized interfaces for GPU operations.

Examples:

- OpenGL
- Vulkan
- Direct3D
- Metal
- WebGPU

They expose operations such as:

- Buffer management
- Texture management
- Shader execution
- Pipeline configuration
- Resource binding
- Synchronization
- Rendering commands

### 19.9.3 Shader Programming

A shader is a GPU program that performs a particular stage of graphics processing or general-purpose computation.

#### Vertex Shader

Processes vertices and typically transforms their positions.

#### Fragment Shader

Computes fragment outputs such as color.

#### Geometry Shader

Can process and generate geometric primitives in APIs that support it.

#### Tessellation Shaders

Control subdivision of patches into smaller geometric primitives.

#### Compute Shader

Performs general-purpose GPU computation outside the traditional graphics pipeline.

### Shader Languages

- GLSL
- HLSL
- Metal Shading Language
- WGSL

### 19.9.4 GPU Compute

General-Purpose GPU Computing uses GPU hardware for tasks beyond rendering.

Examples:

- Matrix multiplication
- Image filtering
- Numerical simulation
- Signal transforms
- Machine learning
- Particle systems

Frameworks and platforms include:

- CUDA
- OpenCL
- Vulkan Compute
- WebGPU Compute
- ROCm

### 19.9.5 GPU Memory Hierarchy

Important memory concepts:

- Global memory
- Shared memory
- Registers
- Cache
- Constant memory
- Texture memory

Performance depends on:

- Memory bandwidth
- Data locality
- Coalesced memory access
- Occupancy
- Synchronization
- Compute intensity

### 19.9.6 Parallel Programming Concepts

- Threads
- Thread blocks
- Warps or wavefronts
- Workgroups
- Synchronization barriers
- Atomic operations
- Race conditions
- Memory consistency

### 19.9.7 GPU Optimization

Common strategies:

- Minimize data transfers
- Maximize parallel work
- Avoid unnecessary synchronization
- Improve memory locality
- Use appropriate precision
- Reduce branching divergence
- Profile kernel execution
- Fuse compatible operations

**Recall:** Graphics APIs control GPU rendering. Shaders perform programmable GPU operations. Compute APIs extend GPU acceleration to general numerical workloads.

---

## 19.10 Digital Signal Processing Foundations

### 19.10.1 Signal Definition

A signal is a function that represents information varying with one or more independent variables.

Examples:

- Audio pressure over time
- Voltage over time
- Image intensity over space
- Temperature over time
- Acceleration from sensors
- Electromagnetic waveforms

Mathematically:

\[
x(t)
\]

represents a continuous-time signal.

\[
x[n]
\]

represents a discrete-time signal.

### 19.10.2 Signal Classification

| Classification | Types |
|---|---|
| Time representation | Continuous, discrete |
| Amplitude | Continuous, quantized |
| Predictability | Deterministic, random |
| Periodicity | Periodic, aperiodic |
| Energy | Energy, power |
| Symmetry | Even, odd |
| Direction | Causal, non-causal |

### 19.10.3 Continuous-Time Signals

Defined for every value of continuous time.

Example:

\[
x(t)=A\sin(2\pi ft+\phi)
\]

Where:

- \(A\): Amplitude
- \(f\): Frequency
- \(\phi\): Phase

### 19.10.4 Discrete-Time Signals

Defined only at discrete sample indices.

\[
x[n]=A\sin(\omega n+\phi)
\]

Where:

\[
\omega=2\pi\frac{f}{f_s}
\]

Here \(f_s\) is the sampling frequency.

### 19.10.5 Signal Properties

**Amplitude:** Magnitude of the signal.

**Frequency:** Number of cycles per second.

**Period:**

\[
T=\frac{1}{f}
\]

**Phase:** Relative position within a cycle.

**Wavelength:**

\[
\lambda=\frac{v}{f}
\]

Where \(v\) is propagation speed.

### 19.10.6 Periodic Signals

A continuous-time periodic signal satisfies:

\[
x(t+T)=x(t)
\]

A discrete-time periodic signal satisfies:

\[
x[n+N]=x[n]
\]

for an integer period \(N\).

### 19.10.7 Even and Odd Signals

**Even:**

\[
x(-t)=x(t)
\]

**Odd:**

\[
x(-t)=-x(t)
\]

Any signal can be decomposed into even and odd components:

\[
x_e(t)=\frac{x(t)+x(-t)}{2}
\]

\[
x_o(t)=\frac{x(t)-x(-t)}{2}
\]

### 19.10.8 Energy and Power Signals

For a continuous-time signal, energy is:

\[
E=\int_{-\infty}^{\infty}|x(t)|^2dt
\]

Average power is:

\[
P=\lim_{T\rightarrow\infty}
\frac{1}{2T}
\int_{-T}^{T}|x(t)|^2dt
\]

Discrete-time equivalents use summation.

An energy signal has finite energy and typically zero average power.

A power signal has finite, nonzero average power and generally infinite total energy.

### 19.10.9 Linear Time-Invariant Systems

An LTI system satisfies two properties:

**Linearity:** Superposition holds.

\[
T(ax_1+bx_2)=aT(x_1)+bT(x_2)
\]

**Time invariance:** A time shift in the input produces the same time shift in the output.

LTI systems are foundational in classical signal processing.

### 19.10.10 Impulse Response

The impulse response \(h(t)\) is the output of an LTI system when its input is an impulse.

For a discrete-time LTI system:

\[
y[n]=x[n]*h[n]
\]

The symbol \(*\) denotes convolution.

### 19.10.11 Convolution

Continuous-time convolution:

\[
y(t)=\int_{-\infty}^{\infty}
x(\tau)h(t-\tau)d\tau
\]

Discrete-time convolution:

\[
y[n]=\sum_{k=-\infty}^{\infty}
x[k]h[n-k]
\]

Convolution describes how an LTI system transforms an input signal.

Applications:

- Filtering
- Image blurring
- Audio effects
- System response
- Neural network convolution

### 19.10.12 Correlation

Correlation measures similarity between signals as one is shifted relative to another.

Cross-correlation:

\[
R_{xy}[\ell]=
\sum_nx[n]y[n+\ell]
\]

Applications:

- Signal alignment
- Pattern detection
- Radar
- Communication systems
- Image matching
- Time-delay estimation

### 19.10.13 Signal-to-Noise Ratio

SNR compares signal power with noise power.

\[
SNR=\frac{P_{signal}}{P_{noise}}
\]

In decibels:

\[
SNR_{dB}=10\log_{10}
\left(\frac{P_{signal}}{P_{noise}}\right)
\]

For equal impedance and power proportional to squared amplitude:

\[
SNR_{dB}=20\log_{10}
\left(\frac{A_{signal}}{A_{noise}}\right)
\]

### 19.10.14 Noise Types

- White noise
- Gaussian noise
- Impulse noise
- Quantization noise
- Thermal noise
- Shot noise
- Colored noise
- Environmental noise

**Recall:** A signal carries information. An LTI system transforms signals through convolution, while correlation measures similarity and SNR quantifies signal quality.

---

## 19.11 Sampling, Quantization, and Reconstruction

### 19.11.1 Sampling

Sampling converts a continuous-time signal into a discrete-time sequence.

\[
x[n]=x(nT_s)
\]

Where:

\[
T_s=\frac{1}{f_s}
\]

- \(T_s\): Sampling interval
- \(f_s\): Sampling frequency

### 19.11.2 Nyquist-Shannon Sampling Theorem

A band-limited signal with maximum frequency \(f_{max}\) can theoretically be reconstructed from uniform samples when:

\[
f_s>2f_{max}
\]

The minimum theoretical sampling frequency is known as the Nyquist rate.

The theorem assumes ideal conditions. Practical systems need transition bands and anti-aliasing filters.

### 19.11.3 Aliasing

Aliasing occurs when sampling is insufficient to represent signal frequencies correctly.

High-frequency components may appear as lower-frequency components in the sampled signal.

```text
Original High-Frequency Signal
       /\/\/\/\/\/\/\/\
              |
              v
       Insufficient Sampling
              |
              v
       Incorrect Representation
```

### 19.11.4 Anti-Aliasing Filters

An anti-aliasing filter limits frequencies before sampling.

Commonly implemented as a low-pass analog filter before an analog-to-digital converter.

### 19.11.5 Quantization

Quantization maps continuous amplitude values into discrete levels.

For an ideal uniform quantizer:

\[
\Delta=\frac{V_{max}-V_{min}}{L}
\]

Where:

- \(\Delta\): Quantization step size
- \(L\): Number of quantization intervals

For \(b\) bits:

\[
L=2^b
\]

### 19.11.6 Quantization Error

Quantization error is the difference between the original value and the quantized value.

\[
e_q=x-x_q
\]

For an ideal uniform quantizer, the error is often approximated as uniformly distributed over a quantization interval under suitable assumptions.

### 19.11.7 Analog-to-Digital Conversion

ADC converts analog signals into digital representations.

```text
        Analog Signal
              |
              v
        Anti-Aliasing
           Filter
              |
              v
          Sampling
              |
              v
         Quantization
              |
              v
          Encoding
              |
              v
         Digital Signal
```

### 19.11.8 Digital-to-Analog Conversion

DAC reconstructs an analog waveform from digital samples.

Typical components:

- Digital input
- Conversion circuitry
- Reconstruction filter
- Analog output

### 19.11.9 Resolution and Dynamic Range

ADC resolution determines the number of quantization levels.

Higher bit depth generally permits finer amplitude representation.

Dynamic range measures the range between the smallest and largest representable or usable signal levels under defined conditions.

### 19.11.10 Oversampling

Oversampling samples above the minimum theoretical rate.

Potential benefits:

- Relaxed analog filter requirements
- Improved noise shaping in some systems
- More flexible digital processing

### 19.11.11 Sigma-Delta Conversion

Sigma-delta ADCs use oversampling and noise shaping to achieve high effective resolution over a limited bandwidth.

Applications:

- Audio converters
- Precision measurement
- Sensor interfaces

**Recall:** Sampling discretizes time. Quantization discretizes amplitude. Aliasing is a sampling problem, while quantization error is an amplitude-representation problem.

---

## 19.12 Fourier Analysis and Frequency-Domain Processing

### 19.12.1 Frequency Domain

A signal can be analyzed in terms of its frequency components rather than only its variation over time.

Time domain:

\[
x(t)
\]

Frequency domain:

\[
X(f)
\]

Frequency analysis reveals:

- Dominant frequencies
- Harmonics
- Bandwidth
- Periodicity
- Spectral noise
- Frequency-dependent system behavior

### 19.12.2 Fourier Series

A periodic signal can be represented as a sum of sinusoidal components.

A trigonometric Fourier series:

\[
x(t)=\frac{a_0}{2}+
\sum_{n=1}^{\infty}
[a_n\cos(n\omega_0t)+b_n\sin(n\omega_0t)]
\]

Where:

\[
\omega_0=\frac{2\pi}{T}
\]

### 19.12.3 Fourier Transform

The continuous-time Fourier transform is:

\[
X(f)=\int_{-\infty}^{\infty}
x(t)e^{-j2\pi ft}dt
\]

Inverse Fourier transform:

\[
x(t)=\int_{-\infty}^{\infty}
X(f)e^{j2\pi ft}df
\]

The Fourier transform represents a signal through its frequency components.

### 19.12.4 Discrete-Time Fourier Transform

\[
X(e^{j\omega})=
\sum_{n=-\infty}^{\infty}
x[n]e^{-j\omega n}
\]

The DTFT is continuous in frequency and periodic with period \(2\pi\).

### 19.12.5 Discrete Fourier Transform

For \(N\) samples:

\[
X[k]=\sum_{n=0}^{N-1}
x[n]e^{-j2\pi kn/N}
\]

Inverse DFT:

\[
x[n]=\frac{1}{N}
\sum_{k=0}^{N-1}
X[k]e^{j2\pi kn/N}
\]

### 19.12.6 Fast Fourier Transform

FFT is a family of algorithms that computes the DFT efficiently.

Typical complexity:

\[
O(N\log N)
\]

Compared with direct DFT computation:

\[
O(N^2)
\]

Applications:

- Audio analysis
- Spectrum estimation
- Filtering
- Image processing
- Communication systems
- Scientific computing

### 19.12.7 Frequency Resolution

For an \(N\)-point DFT with sampling frequency \(f_s\):

\[
\Delta f=\frac{f_s}{N}
\]

Longer observation windows generally provide finer frequency-bin spacing.

### 19.12.8 Spectral Leakage

Spectral leakage occurs when a finite observation window does not contain an integer number of cycles of the signal's frequency components.

This spreads energy across multiple frequency bins.

### 19.12.9 Window Functions

Window functions reduce spectral leakage by tapering the signal at its boundaries.

Common windows:

- Rectangular
- Hann
- Hamming
- Blackman
- Kaiser

### 19.12.10 Short-Time Fourier Transform

The STFT analyzes how frequency content changes over time.

\[
STFT\{x[n]\}(m,\omega)=
\sum_nx[n]w[n-mH]e^{-j\omega n}
\]

Where:

- \(w[n]\): Window function
- \(H\): Hop size
- \(m\): Time-frame index

### 19.12.11 Spectrogram

A spectrogram visualizes signal energy over time and frequency.

```text
Frequency
   ^
   |
   |       High-frequency energy
   |       ::::::::::
   |
   |  ::::::::::::::::::
   |  Low-frequency energy
   |
   +----------------------------> Time
```

It is widely used in audio, speech, vibration analysis, and biomedical signals.

### 19.12.12 Time-Frequency Trade-off

A short window gives better time localization but poorer frequency resolution.

A long window gives better frequency resolution but poorer time localization.

This is a central limitation of conventional windowed Fourier analysis.

### 19.12.13 Wavelet Transform

Wavelet analysis represents signals using localized functions at different scales.

Applications:

- Transient detection
- Denoising
- Image compression
- Biomedical signal analysis
- Non-stationary signals

Unlike a single fixed-size Fourier window, wavelets support multi-resolution analysis.

**Recall:** Fourier analysis decomposes signals into frequency components. FFT makes DFT computation efficient. STFT and wavelets help analyze signals whose frequency content changes over time.

---

## 19.13 Digital Filters

### 19.13.1 Filtering

A digital filter modifies a signal to enhance useful components or suppress unwanted components.

Applications:

- Noise reduction
- Audio equalization
- Sensor processing
- Image enhancement
- Communication systems
- Biomedical measurements

### 19.13.2 Filter Classification by Frequency Response

| Filter | Function |
|---|---|
| Low-pass | Passes low frequencies |
| High-pass | Passes high frequencies |
| Band-pass | Passes a frequency band |
| Band-stop | Attenuates a frequency band |
| Notch | Strongly suppresses a narrow frequency |
| All-pass | Changes phase while preserving magnitude |

### 19.13.3 Filter Classification by Implementation

Two major digital filter families:

- FIR: Finite Impulse Response
- IIR: Infinite Impulse Response

### 19.13.4 FIR Filters

An FIR filter uses a finite number of input samples.

\[
y[n]=\sum_{k=0}^{M}b_kx[n-k]
\]

Properties:

- Always BIBO-stable for finite coefficients.
- Can achieve exact linear phase under symmetric or antisymmetric coefficient conditions.
- May require more coefficients than an IIR filter for comparable selectivity.

### 19.13.5 IIR Filters

An IIR filter uses both input and previous output samples.

\[
y[n]=
\sum_{k=0}^{M}b_kx[n-k]
-\sum_{k=1}^{N}a_ky[n-k]
\]

Properties:

- Recursive structure
- Potentially lower computational cost
- Can become unstable with unsuitable coefficients
- Generally nonlinear phase

### 19.13.6 Filter Design

Common design approaches:

- Window method
- Frequency sampling
- Parks-McClellan optimization
- Bilinear transform
- Impulse invariance

### 19.13.7 Butterworth Filter

A Butterworth filter has a maximally flat magnitude response in its passband.

It is useful when smooth passband behavior is desired.

### 19.13.8 Chebyshev Filters

**Type I:** Allows passband ripple.

**Type II:** Allows stopband ripple.

Chebyshev filters trade ripple behavior for sharper transitions compared with Butterworth filters of similar order.

### 19.13.9 Elliptic Filter

An elliptic filter allows ripple in both passband and stopband and can achieve sharp transition characteristics for a given order.

### 19.13.10 Bessel Filter

Bessel filters are designed for favorable phase and group-delay characteristics.

They are useful when waveform shape preservation is important.

### 19.13.11 Filter Response

Important characteristics:

- Passband
- Stopband
- Transition band
- Cutoff frequency
- Ripple
- Attenuation
- Phase response
- Group delay

### 19.13.12 Adaptive Filtering

Adaptive filters adjust their coefficients based on observed input and error signals.

Common algorithms:

- LMS
- NLMS
- RLS

Applications:

- Echo cancellation
- Noise cancellation
- Channel equalization
- System identification
- Biomedical signal processing

### 19.13.13 Kalman Filtering

The Kalman filter estimates the internal state of a dynamic system from noisy measurements.

A linear state-space model:

\[
x_k=Ax_{k-1}+Bu_k+w_k
\]

\[
z_k=Hx_k+v_k
\]

Where:

- \(x_k\): State
- \(u_k\): Control input
- \(z_k\): Measurement
- \(w_k\): Process noise
- \(v_k\): Measurement noise

The algorithm alternates between:

1. Prediction
2. Measurement update

Applications:

- Navigation
- Robotics
- Sensor fusion
- Tracking
- Embedded systems

### 19.13.14 Extended and Unscented Kalman Filters

**Extended Kalman Filter (EKF):** Linearizes nonlinear systems around an estimated state using Jacobians.

**Unscented Kalman Filter (UKF):** Uses deterministic sigma points to approximate the propagation of mean and covariance through nonlinear transformations.

### 19.13.15 Particle Filtering

Particle filters represent probability distributions using weighted samples.

They are useful for nonlinear and non-Gaussian state estimation problems.

**Recall:** FIR and IIR describe filter structures. Butterworth, Chebyshev, and elliptic describe design families. Adaptive and Kalman filters address changing or uncertain systems.

---

## 19.14 Audio and Speech Signal Processing

### 19.14.1 Digital Audio

Digital audio represents sound as discrete numerical samples.

A sampled audio signal:

\[
x[n]
\]

Common properties:

- Sample rate
- Bit depth
- Channel count
- Dynamic range
- Encoding format

### 19.14.2 Audio Sample Rates

Common sample rates include:

- 8 kHz
- 16 kHz
- 22.05 kHz
- 44.1 kHz
- 48 kHz
- 96 kHz
- 192 kHz

The required sample rate depends on the signal bandwidth and application.

### 19.14.3 Audio Quantization

Bit depth controls the number of representable amplitude levels.

Examples:

- 8-bit
- 16-bit
- 24-bit
- 32-bit floating point

### 19.14.4 Audio Channels

- Mono: One channel
- Stereo: Two channels
- Surround: Multiple spatial channels
- Ambisonics: Spatial audio representation

### 19.14.5 Audio Compression

**Lossless compression:** Preserves the original digital samples exactly.

Examples:

- FLAC
- ALAC

**Lossy compression:** Removes information based on perceptual or coding models.

Examples:

- MP3
- AAC
- Opus

### 19.14.6 Psychoacoustics

Psychoacoustics studies how humans perceive sound.

Concepts:

- Frequency masking
- Temporal masking
- Equal-loudness contours
- Pitch perception
- Loudness
- Spatial hearing

These concepts inform perceptual audio compression and sound design.

### 19.14.7 Audio Feature Extraction

Common features:

- Short-time energy
- Zero-crossing rate
- Spectral centroid
- Spectral bandwidth
- Spectral roll-off
- Mel-frequency cepstral coefficients (MFCC)
- Chroma features
- Spectral flux

### 19.14.8 Mel Scale

The Mel scale approximates perceptual frequency spacing.

A commonly used approximation is:

\[
m=2595\log_{10}\left(1+\frac{f}{700}\right)
\]

### 19.14.9 MFCC

Mel-Frequency Cepstral Coefficients summarize the spectral envelope of an audio signal.

Typical process:

```text
        Audio Signal
             |
             v
        Framing
             |
             v
          Window
             |
             v
            FFT
             |
             v
      Mel Filter Bank
             |
             v
         Log Energy
             |
             v
           DCT
             |
             v
           MFCC
```

Applications:

- Speech recognition
- Speaker characterization
- Audio classification

### 19.14.10 Speech Processing

Speech systems process human vocal signals.

Major areas:

- Speech enhancement
- Voice activity detection
- Speech recognition
- Speaker recognition
- Speech synthesis
- Speaker diarization

### 19.14.11 Speech Recognition

Automatic Speech Recognition converts speech into text.

Important components:

- Acoustic modeling
- Language modeling
- Feature representation
- Decoding
- Alignment

Modern systems may use end-to-end neural architectures.

### 19.14.12 Speech Enhancement

Improves speech quality by suppressing noise and interference.

Methods:

- Spectral subtraction
- Wiener filtering
- Adaptive filtering
- Neural denoising

### 19.14.13 Echo Cancellation

Acoustic echo cancellation estimates and subtracts delayed acoustic feedback.

Applications:

- Telephony
- Video conferencing
- Hands-free devices

### 19.14.14 Text-to-Speech

Text-to-speech systems convert linguistic representations into audio.

Approaches include:

- Concatenative synthesis
- Statistical parametric synthesis
- Neural TTS
- Vocoder-based generation

### 19.14.15 Audio Event Detection

Identifies sound events such as:

- Machinery
- Alarms
- Vehicles
- Environmental sounds
- Human activities

Applications include industrial monitoring, smart devices, and safety systems.

**Recall:** Digital audio is sampled and quantized sound. Audio processing includes filtering, compression, feature extraction, speech recognition, enhancement, and synthesis.

---

## 19.15 Image Processing and Image Enhancement

### 19.15.1 Digital Image Processing

Image processing transforms and analyzes digital images.

Major objectives:

- Enhancement
- Restoration
- Segmentation
- Compression
- Feature extraction
- Geometric correction
- Noise removal

### 19.15.2 Image Filtering

A spatial filter operates on local image neighborhoods.

A convolution kernel:

\[
K=
\begin{bmatrix}
k_{11}&k_{12}&k_{13}\\
k_{21}&k_{22}&k_{23}\\
k_{31}&k_{32}&k_{33}
\end{bmatrix}
\]

The filter is applied over the image to calculate output pixel values.

### 19.15.3 Smoothing Filters

**Mean filter:** Replaces each pixel with the average of neighboring values.

**Gaussian filter:** Uses Gaussian weights to smooth images.

**Median filter:** Replaces each pixel with the median of neighboring values.

Median filtering is particularly useful for impulse noise.

### 19.15.4 Sharpening Filters

Enhance local contrast and edge details.

Methods:

- Laplacian filtering
- High-pass filtering
- Unsharp masking
- High-boost filtering

### 19.15.5 Edge Detection

Identifies significant intensity changes.

Common operators:

- Sobel
- Prewitt
- Roberts
- Laplacian
- Canny

### 19.15.6 Histogram Processing

An image histogram shows the distribution of intensity values.

Applications:

- Contrast analysis
- Exposure analysis
- Threshold selection
- Image enhancement

**Histogram equalization:** Redistributes intensity values to improve contrast under suitable conditions.

**Adaptive histogram equalization:** Performs local contrast enhancement.

CLAHE limits contrast amplification to reduce excessive noise enhancement.

### 19.15.7 Morphological Operations

Morphology processes image structures using a structuring element.

**Erosion:** Shrinks foreground regions.

**Dilation:** Expands foreground regions.

**Opening:** Erosion followed by dilation.

**Closing:** Dilation followed by erosion.

Applications:

- Noise removal
- Shape analysis
- Boundary processing
- Binary image cleanup

### 19.15.8 Image Restoration

Restoration attempts to recover an image degraded by noise, blur, or other distortions.

Methods:

- Wiener filtering
- Deconvolution
- Blind deconvolution
- Regularized reconstruction
- Learned restoration

### 19.15.9 Image Registration

Aligns multiple images into a common coordinate system.

Applications:

- Medical imaging
- Remote sensing
- Panorama creation
- Change detection
- Multispectral image fusion

### 19.15.10 Image Segmentation

Separates an image into meaningful regions.

Methods:

- Thresholding
- Region growing
- Watershed
- Clustering
- Graph cuts
- CNN-based segmentation
- Transformer-based segmentation

### 19.15.11 Image Quality Metrics

**Mean Squared Error:**

\[
MSE=\frac{1}{N}\sum_i(x_i-\hat x_i)^2
\]

**Peak Signal-to-Noise Ratio:**

\[
PSNR=10\log_{10}\left(\frac{MAX^2}{MSE}\right)
\]

**Structural Similarity Index (SSIM):** Compares luminance, contrast, and structural similarity.

These metrics do not always match human visual perception, so subjective evaluation can also be necessary.

**Recall:** Image processing modifies and analyzes pixel data. Filtering, enhancement, morphology, restoration, and segmentation are major processing operations.

---

## 19.16 Video Processing and Compression

### 19.16.1 Digital Video

Video is a time-ordered sequence of images called frames.

A video stream can be represented as:

\[
V(x,y,t)
\]

Where:

- \(x,y\): Spatial coordinates
- \(t\): Time

### 19.16.2 Frame Rate

Frame rate measures the number of frames displayed per second.

Common values:

- 24 FPS
- 25 FPS
- 30 FPS
- 50 FPS
- 60 FPS
- 120 FPS

### 19.16.3 Video Properties

- Resolution
- Frame rate
- Color depth
- Chroma subsampling
- Bitrate
- Codec
- Container
- Dynamic range
- Audio synchronization

### 19.16.4 Video Compression

Video compression reduces storage and transmission requirements.

Two major approaches:

**Intra-frame compression:** Compresses each frame independently.

**Inter-frame compression:** Exploits similarities between frames.

### 19.16.5 Motion Estimation

Estimates movement between video frames.

A common technique is block matching.

The algorithm searches for a similar block in another frame and estimates its displacement.

### 19.16.6 Motion Compensation

Uses estimated motion to predict frames from previously decoded information.

### 19.16.7 Video Coding Concepts

- I-frames: Independently coded frames.
- P-frames: Predicted frames.
- B-frames: Bidirectionally predicted frames.
- Motion vectors
- Residual coding
- Transform coding
- Quantization
- Entropy coding

### 19.16.8 Video Codecs

Examples:

- H.264/AVC
- H.265/HEVC
- AV1
- VP9
- VVC/H.266

### 19.16.9 Containers

A container stores encoded video, audio, metadata, and synchronization information.

Examples:

- MP4
- MKV
- MOV
- WebM

A codec and a container are different concepts.

### 19.16.10 Chroma Subsampling

Human vision is generally more sensitive to luminance detail than chrominance detail.

Common formats:

- 4:4:4
- 4:2:2
- 4:2:0

Chroma subsampling reduces color information while preserving more luminance detail.

### 19.16.11 Video Quality Metrics

- PSNR
- SSIM
- VMAF
- Bitrate
- Frame drop rate
- Latency

Perceptual quality should be evaluated under realistic viewing conditions.

### 19.16.12 Streaming

Video streaming delivers media progressively over a network.

Important technologies:

- HLS
- MPEG-DASH
- Adaptive bitrate streaming
- Segment-based delivery
- Buffer management
- Content delivery networks

### 19.16.13 Real-Time Video Processing

Applications:

- Video conferencing
- Robotics
- Surveillance
- Live broadcasting
- Augmented reality

Important constraints:

- End-to-end latency
- Frame synchronization
- Encoding delay
- Network jitter
- Buffering
- Computational throughput

**Recall:** Video processing extends image processing across time. Compression uses spatial and temporal redundancy to reduce bandwidth and storage requirements.

---

## 19.17 Scientific Visualization and Computational Imaging

### 19.17.1 Scientific Visualization

Scientific visualization transforms numerical and scientific data into visual representations that support analysis and communication.

Applications:

- Computational fluid dynamics
- Weather modeling
- Medical research
- Physics simulation
- Geoscience
- Engineering analysis
- Molecular visualization

### 19.17.2 Data Visualization Types

| Visualization | Purpose |
|---|---|
| Line plot | Time-series trends |
| Scatter plot | Relationships between variables |
| Heatmap | Spatial or matrix-valued intensity |
| Contour plot | Equal-value regions |
| Surface plot | 3D scalar surfaces |
| Volume rendering | Volumetric data |
| Vector field plot | Direction and magnitude |
| Streamlines | Flow visualization |

### 19.17.3 Scalar Fields

A scalar field assigns a scalar value to every point in a domain.

\[
f(x,y,z)
\]

Examples:

- Temperature
- Pressure
- Density
- Electric potential

### 19.17.4 Vector Fields

A vector field assigns a vector to each point.

\[
\mathbf{F}(x,y,z)=
\begin{bmatrix}
F_x\\F_y\\F_z
\end{bmatrix}
\]

Examples:

- Fluid velocity
- Magnetic field
- Gravitational field
- Wind direction

### 19.17.5 Volume Rendering

Volume rendering visualizes three-dimensional datasets without necessarily extracting a surface mesh.

Methods include:

- Direct volume rendering
- Ray casting
- Maximum intensity projection
- Isosurface extraction

### 19.17.6 Medical Imaging

Important imaging modalities:

- X-ray
- CT
- MRI
- Ultrasound
- PET
- SPECT

Each modality produces different data characteristics and requires appropriate reconstruction and visualization methods.

### 19.17.7 Tomographic Reconstruction

Tomography reconstructs internal structures from measurements collected at multiple viewing angles.

Filtered back projection and iterative reconstruction are important approaches.

### 19.17.8 Computational Photography

Combines imaging hardware and computation to improve or extend photographic capabilities.

Applications:

- HDR imaging
- Image stacking
- Panorama stitching
- Computational bokeh
- Low-light enhancement
- Multi-frame denoising

### 19.17.9 Photogrammetry

Photogrammetry estimates geometric information from photographs.

Applications:

- 3D reconstruction
- Mapping
- Surveying
- Cultural heritage preservation
- Terrain modeling

### 19.17.10 Remote Sensing

Uses sensors on satellites, aircraft, and other platforms to collect information about Earth's surface and atmosphere.

Important concepts:

- Multispectral imaging
- Hyperspectral imaging
- Spatial resolution
- Spectral resolution
- Temporal resolution
- Radiometric resolution
- Georeferencing

**Recall:** Scientific visualization converts complex numerical structures into interpretable visual representations. Computational imaging reconstructs useful information from measured signals.

---

## 19.18 Applications and Cross-Disciplinary Connections

### 19.18.1 Graphics and Game Development

Relevant areas:

- Real-time rendering
- Physics simulation
- Animation
- Shader programming
- Scene graphs
- Spatial audio
- GPU optimization

Common engines:

- Unreal Engine
- Unity
- Godot

### 19.18.2 Robotics and Autonomous Systems

Graphics and signal processing support:

- Camera perception
- LiDAR processing
- Visual odometry
- SLAM
- Sensor fusion
- Robot localization
- Motion planning

### 19.18.3 Embedded Systems

Embedded DSP systems process signals under resource constraints.

Examples:

- Microphone processing
- Motor control
- Vibration monitoring
- ECG processing
- Radar processing
- Industrial sensors

Important concerns:

- Fixed-point arithmetic
- Memory constraints
- Real-time deadlines
- Interrupt latency
- DMA
- Power consumption
- Hardware accelerators

### 19.18.4 Fintech and Payment Systems

Potential applications:

- OCR of transaction documents
- QR-code image processing
- Document and identity verification
- Audio-based terminal interaction
- Camera-assisted merchant onboarding
- Fraud-pattern visualization
- Device signal analysis

Security and privacy requirements are essential when handling payment or identity information.

### 19.18.5 Healthcare

Applications:

- Medical image reconstruction
- Ultrasound enhancement
- ECG and EEG processing
- Speech interfaces
- Surgical visualization
- Image-based diagnosis assistance

Medical systems require validation, data protection, and appropriate clinical oversight.

### 19.18.6 Artificial Intelligence

Graphics and signal processing provide input representations and computational operations for AI.

Examples:

- CNN convolution
- Image augmentation
- Spectrogram-based audio models
- Video transformers
- Neural rendering
- 3D scene understanding
- GPU-accelerated training

### 19.18.7 Augmented and Virtual Reality

AR and VR combine graphics, tracking, geometry, and sensor processing.

Important concepts:

- Head tracking
- Pose estimation
- Stereoscopic rendering
- Spatial mapping
- Foveated rendering
- Motion-to-photon latency
- Spatial audio

---

## 19.19 Practical Tools and Ecosystem

### Graphics and 3D Modeling

| Tool | Primary use |
|---|---|
| Blender | 3D modeling, animation, rendering |
| Autodesk Maya | 3D animation and production |
| Autodesk 3ds Max | 3D modeling and visualization |
| FreeCAD | Parametric CAD |
| OpenSCAD | Programmatic 3D CAD |
| Inkscape | Vector graphics |
| GIMP | Raster image editing |
| Krita | Digital painting |
| Godot | Game engine |
| Unity | Real-time 3D engine |
| Unreal Engine | High-end real-time rendering |

### Graphics APIs and GPU Development

| Technology | Primary use |
|---|---|
| OpenGL | Cross-platform graphics API |
| Vulkan | Explicit low-level graphics and compute |
| Direct3D | Microsoft graphics API |
| Metal | Apple graphics and compute |
| WebGPU | Modern web graphics and compute |
| CUDA | NVIDIA GPU computing |
| OpenCL | Heterogeneous parallel computing |
| GLSL | Shader language |
| HLSL | Shader language |
| WGSL | WebGPU shader language |

### Signal Processing and Scientific Computing

| Tool | Primary use |
|---|---|
| NumPy | Numerical arrays |
| SciPy | Scientific and signal-processing algorithms |
| Matplotlib | Visualization |
| librosa | Audio analysis |
| OpenCV | Image and video processing |
| scikit-image | Image processing |
| MATLAB | Numerical computing and signal processing |
| GNU Octave | MATLAB-compatible numerical computing |
| SoX | Audio processing |
| FFmpeg | Audio/video processing |
| GStreamer | Media pipelines |
| GNU Radio | Software-defined radio |

### Relevant Programming Languages

- C: Embedded and performance-sensitive DSP.
- C++: Graphics engines and high-performance processing.
- Python: Scientific computing and prototyping.
- Rust: Systems programming and performance-oriented applications.
- GLSL/HLSL/WGSL: GPU shader development.
- CUDA C++: NVIDIA GPU programming.

---

## 19.20 Practical Laboratories and Projects

### Lab 1 — 2D Geometric Transformation

**Objective:** Understand matrix-based transformations.

Tasks:

1. Represent a polygon using vertices.
2. Translate the polygon.
3. Scale it.
4. Rotate it.
5. Apply reflection.
6. Combine multiple transformations.
7. Visualize transformation order.

Tools: Python, NumPy, Matplotlib.

Deliverable: A 2D transformation visualizer.

### Lab 2 — 3D Modeling

**Objective:** Understand geometric representations.

Tasks:

1. Create basic 3D primitives.
2. Explore mesh vertices and faces.
3. Apply transformations.
4. Calculate surface normals.
5. Create a material.
6. Render the model.

Tools: Blender or FreeCAD.

Deliverable: A modeled and rendered 3D object.

### Lab 3 — Camera Projection

**Objective:** Understand how 3D coordinates become image coordinates.

Tasks:

1. Create a set of 3D points.
2. Define camera intrinsics.
3. Define camera extrinsics.
4. Apply perspective projection.
5. Visualize the projected points.
6. Change focal length and camera position.

Tools: Python, NumPy, OpenCV.

Deliverable: A camera projection simulator.

### Lab 4 — Basic Rendering and Shaders

**Objective:** Understand the graphics pipeline.

Tasks:

1. Create a triangle.
2. Upload vertex data.
3. Implement a vertex shader.
4. Implement a fragment shader.
5. Change vertex positions.
6. Apply color interpolation.
7. Explore depth testing.

Tools: OpenGL or WebGPU.

Deliverable: A basic GPU rendering application.

### Lab 5 — Audio Sampling and Quantization

**Objective:** Understand analog-to-digital signal representation.

Tasks:

1. Generate a sinusoidal signal.
2. Sample it at different rates.
3. Apply quantization.
4. Compare bit depths.
5. Observe quantization error.
6. Demonstrate aliasing.

Tools: Python, NumPy, Matplotlib.

Deliverable: A sampling and quantization visualizer.

### Lab 6 — Fourier Analysis

**Objective:** Analyze frequency components.

Tasks:

1. Generate a composite signal.
2. Calculate its FFT.
3. Plot the magnitude spectrum.
4. Identify dominant frequencies.
5. Apply window functions.
6. Compare spectral leakage.
7. Generate a spectrogram.

Tools: NumPy, SciPy, Matplotlib.

Deliverable: A frequency-domain analysis notebook.

### Lab 7 — Digital Filter Design

**Objective:** Understand digital filtering.

Tasks:

1. Generate a noisy signal.
2. Design a low-pass filter.
3. Apply a high-pass filter.
4. Compare FIR and IIR.
5. Plot frequency responses.
6. Measure output SNR.
7. Analyze phase behavior.

Tools: SciPy, NumPy.

Deliverable: A digital filter comparison report.

### Lab 8 — Image Processing

**Objective:** Implement image enhancement techniques.

Tasks:

1. Load an image.
2. Convert it to grayscale.
3. Apply Gaussian smoothing.
4. Detect edges.
5. Apply histogram equalization.
6. Perform morphological operations.
7. Compare output quality.

Tools: OpenCV, scikit-image.

Deliverable: An image-processing toolkit.

### Lab 9 — Video Processing

**Objective:** Process and analyze video frames.

Tasks:

1. Load a video.
2. Extract frames.
3. Change frame rate.
4. Apply image filters.
5. Detect motion.
6. Encode the processed video.
7. Compare file size and quality.

Tools: OpenCV, FFmpeg.

Deliverable: A basic video-processing pipeline.

### Lab 10 — Real-Time Embedded DSP

**Objective:** Process sensor signals under embedded constraints.

Tasks:

1. Acquire sensor data.
2. Apply digital filtering.
3. Calculate moving averages.
4. Detect signal thresholds.
5. Measure processing latency.
6. Evaluate memory use.
7. Test timing behavior.

Tools: C, Embedded C, microcontroller development board.

Deliverable: A real-time sensor-processing application.

### Lab 11 — 3D Reconstruction

**Objective:** Explore image-based 3D reconstruction.

Tasks:

1. Capture multiple views of an object.
2. Extract image features.
3. Match features between images.
4. Estimate camera poses.
5. Reconstruct sparse geometry.
6. Explore dense reconstruction.
7. Visualize the resulting point cloud.

Tools: OpenCV, COLMAP, Blender.

Deliverable: A basic 3D reconstruction experiment.

### Lab 12 — Integrated Computer Vision and Graphics

**Objective:** Combine perception and rendering.

Tasks:

1. Capture camera input.
2. Detect an object or feature.
3. Estimate its position.
4. Convert the result into 3D coordinates where possible.
5. Render a virtual object at the estimated position.
6. Evaluate alignment and latency.

Tools: OpenCV, Blender, Unity, or a suitable graphics API.

Deliverable: A basic augmented-reality prototype.

---

## 19.21 Mastery Checklist

### Mathematical Foundations

- [ ] Understand vectors and matrices.
- [ ] Perform dot and cross products.
- [ ] Understand homogeneous coordinates.
- [ ] Apply matrix transformations.
- [ ] Understand complex numbers.
- [ ] Use trigonometry and calculus.
- [ ] Understand numerical precision.

### Computer Graphics

- [ ] Distinguish raster and vector graphics.
- [ ] Understand the graphics pipeline.
- [ ] Explain pixels and color spaces.
- [ ] Perform 2D transformations.
- [ ] Understand 3D coordinate systems.
- [ ] Explain meshes and topology.
- [ ] Understand Bézier curves and NURBS.
- [ ] Explain camera projection.
- [ ] Understand rasterization and depth testing.
- [ ] Explain lighting and shading.
- [ ] Understand ray tracing and path tracing.
- [ ] Apply texture mapping and filtering.
- [ ] Understand animation and simulation.

### GPU Programming

- [ ] Understand CPU and GPU differences.
- [ ] Explain graphics APIs.
- [ ] Understand vertex and fragment shaders.
- [ ] Understand compute shaders.
- [ ] Explain GPU memory hierarchy.
- [ ] Understand parallel execution and synchronization.
- [ ] Identify GPU optimization opportunities.

### Digital Signal Processing

- [ ] Distinguish continuous and discrete signals.
- [ ] Understand signal properties.
- [ ] Explain LTI systems.
- [ ] Calculate convolution and correlation.
- [ ] Understand SNR and noise.
- [ ] Explain sampling and quantization.
- [ ] Understand aliasing.
- [ ] Apply Fourier analysis.
- [ ] Explain FFT and STFT.
- [ ] Understand FIR and IIR filters.
- [ ] Explain adaptive filtering.
- [ ] Understand Kalman filtering.

### Audio, Image, and Video

- [ ] Understand digital audio.
- [ ] Explain audio features and MFCC.
- [ ] Understand speech processing.
- [ ] Apply image filtering and enhancement.
- [ ] Understand morphology and segmentation.
- [ ] Explain image quality metrics.
- [ ] Understand video compression.
- [ ] Explain motion estimation.
- [ ] Understand media codecs and containers.

### Applications

- [ ] Understand scientific visualization.
- [ ] Explain computational imaging.
- [ ] Understand photogrammetry.
- [ ] Understand SLAM and robotics connections.
- [ ] Understand embedded DSP constraints.
- [ ] Explain graphics and AI integration.
- [ ] Understand AR/VR processing requirements.

---

## 19.22 Quick Revision

| Concept | Essential idea |
|---|---|
| Vector | Magnitude and direction representation |
| Matrix | Representation of linear operations |
| Homogeneous coordinates | Support affine transformations through matrices |
| Dot product | Measures directional alignment |
| Cross product | Produces a perpendicular vector in 3D |
| Raster graphics | Pixel-based representation |
| Vector graphics | Geometry-based representation |
| Graphics pipeline | Transforms geometry into displayed pixels |
| Translation | Moves an object |
| Scaling | Changes size |
| Rotation | Changes orientation |
| Homogeneous transformation | Combines geometric operations |
| Mesh | Vertices, edges, and faces |
| Bézier curve | Parametric curve controlled by points |
| NURBS | Rational spline geometry |
| Perspective projection | Models depth-dependent apparent size |
| Orthographic projection | Preserves parallel projection geometry |
| Rasterization | Converts primitives into fragments |
| Z-buffer | Resolves depth visibility |
| Shader | GPU program for graphics or computation |
| BRDF | Describes surface reflection |
| Ray tracing | Simulates rays and intersections |
| Path tracing | Estimates light transport through sampled paths |
| Texture mapping | Maps image data onto surfaces |
| Animation | Changes visual state over time |
| Skinning | Deforms a mesh using skeletal transforms |
| DSP | Digital processing of signals |
| Sampling | Converts continuous time to discrete time |
| Quantization | Converts continuous amplitudes into discrete levels |
| Aliasing | Incorrect frequency representation from insufficient sampling |
| Convolution | Describes LTI system output |
| Correlation | Measures similarity between signals |
| Fourier transform | Represents a signal in the frequency domain |
| FFT | Efficient DFT computation |
| STFT | Time-frequency analysis |
| Wavelet transform | Multi-resolution signal analysis |
| FIR | Finite-duration impulse response |
| IIR | Recursive infinite-duration impulse response |
| Kalman filter | Estimates dynamic system states |
| MFCC | Compact representation of audio spectral characteristics |
| Image morphology | Shape-oriented image operations |
| Video codec | Compresses and encodes video |
| Photogrammetry | Estimates geometry from images |
| Scientific visualization | Visualizes scientific data |

### Essential Mathematical Relationships

**2D rotation:**

\[
R(\theta)=
\begin{bmatrix}
\cos\theta&-\sin\theta\\
\sin\theta&\cos\theta
\end{bmatrix}
\]

**3D camera projection:**

\[
\tilde p=K[R|t]\tilde P
\]

**Lambertian diffuse lighting:**

\[
I_d=k_d\max(0,\mathbf n\cdot\mathbf l)
\]

**Newton's second law:**

\[
\mathbf F=m\mathbf a
\]

**Convolution:**

\[
y[n]=\sum_kx[k]h[n-k]
\]

**Nyquist condition:**

\[
f_s>2f_{max}
\]

**DFT:**

\[
X[k]=\sum_{n=0}^{N-1}x[n]e^{-j2\pi kn/N}
\]

**FFT complexity:**

\[
O(N\log N)
\]

**SNR:**

\[
SNR_{dB}=10\log_{10}
\left(\frac{P_{signal}}{P_{noise}}\right)
\]

**PSNR:**

\[
PSNR=10\log_{10}
\left(\frac{MAX^2}{MSE}\right)
\]

---

## 19.23 Transition to Topic 20 — Fintech and Payment Systems

Graphics and Signal Processing provide techniques for representing and interpreting visual and physical information. Fintech and Payment Systems apply computing, networking, cryptography, distributed systems, security, and financial protocols to electronic transactions.

The next topic connects software engineering with real-world payment infrastructure.

```text
            GRAPHICS & SIGNAL PROCESSING
                         |
            +------------+-------------+
            |                          |
       Image Processing           Audio Processing
            |                          |
        OCR / QR                 Voice Interfaces
            |                          |
            +------------+-------------+
                         |
                  FINTECH SYSTEMS
                         |
        +----------------+----------------+
        |                |                |
    POS Devices      Payment APIs     Core Switches
        |                |                |
    QR / EMV          ISO 8583          Routing
        |                |                |
        +----------------+----------------+
                         |
                 PAYMENT ECOSYSTEM
                         |
        +----------------+----------------+
        |                |                |
      Issuers         Acquirers          Networks
        |                |                |
        +----------------+----------------+
                         |
              Secure Transaction Processing
```

**Next topic: #20 · FINTECH & PAYMENT SYSTEMS**

Planned areas:

1. Financial technology foundations
2. Banking and payment ecosystem
3. Payment instruments and transaction lifecycle
4. Card payment architecture
5. EMV and chip-card processing
6. ISO 8583 messaging
7. QR payments and instant payments
8. Payment gateways, switches, and routing
9. Acquiring and merchant management
10. Issuing and card management
11. HSM architecture and cryptography
12. PIN security and key management
13. POS terminals and embedded payment systems
14. Android POS and SoftPOS
15. PCI DSS and payment security
16. Settlement, reconciliation, and disputes
17. Fraud detection and risk management
18. Payment APIs and distributed architecture
19. Payment operations and monitoring
20. Modern payment infrastructure and emerging technologies

**End of Topic 19 — Graphics & Signal Processing.**