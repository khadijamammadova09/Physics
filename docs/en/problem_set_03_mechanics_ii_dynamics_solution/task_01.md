## Problem 1 – Newton's second law (constant force)

### Problem statement

A constant force acts on a body of mass

$$
m = 2\ \text{kg}
$$

with force

$$
\vec{F} = (6,2)\ \text{N}.
$$

The initial velocity is

$$
\vec{v}(0) = (1,-1)\ \text{m/s},
$$

and the initial position is

$$
\vec{r}(0) = (0,0)\ \text{m}.
$$

We will determine:

1. the acceleration $$\vec{a}(t)$$,
2. the velocity $$\vec{v}(t)$$,
3. the position $$\vec{r}(t)$$,
4. the trajectory,
5. the work done by the force up to $$t=3\ \text{s}$$,
6. the consistency with the work-energy theorem.

---

## Theory

According to Newton's second law,

$$
\vec{F} = m\vec{a}.
$$

If the force is constant, then the acceleration is also constant.

For constant acceleration motion:

$$
\vec{v}(t)=\vec{v}_0+\vec{a}t
$$

and

$$
\vec{r}(t)=\vec{r}_0+\vec{v}_0t+\frac{1}{2}\vec{a}t^2.
$$

For a constant force, the work is

$$
W=\vec{F}\cdot \Delta \vec{r}.
$$

The work-energy theorem says

$$
W=\Delta K.
$$

---

## Step 1. Determine the acceleration

We start from Newton's second law:

$$
\vec{F}=m\vec{a}.
$$

To find acceleration, divide the force vector by the mass:

$$
\vec{a}=\frac{\vec{F}}{m}.
$$

Substitute the data:

$$
\vec{a}=\frac{(6,2)}{2}.
$$

Now divide each component separately:

$$
a_x=\frac{6}{2}=3,
\qquad
a_y=\frac{2}{2}=1.
$$

So the acceleration vector is

$$
\vec{a}=(3,1)\ \text{m/s}^2.
$$

Since the force is constant, this does not depend on time. Therefore,

$$
\boxed{\vec{a}(t)=(3,1)\ \text{m/s}^2.}
$$

---

## Step 2. Determine the velocity

For constant acceleration,

$$
\vec{v}(t)=\vec{v}_0+\vec{a}t.
$$

From the problem:

$$
\vec{v}_0=(1,-1),
\qquad
\vec{a}=(3,1).
$$

Substitute:

$$
\vec{v}(t)=(1,-1)+(3,1)t.
$$

Now write the components one by one:

### x-component

$$
v_x(t)=1+3t
$$

because the initial x-velocity is 1 and the x-acceleration is 3.

### y-component

$$
v_y(t)=-1+t
$$

because the initial y-velocity is -1 and the y-acceleration is 1.

Hence,

$$
\boxed{\vec{v}(t)=(1+3t,\,-1+t)\ \text{m/s}.}
$$

---

## Step 3. Determine the position vector

For constant acceleration motion,

$$
\vec{r}(t)=\vec{r}_0+\vec{v}_0t+\frac{1}{2}\vec{a}t^2.
$$

We know that

$$
\vec{r}_0=(0,0),
\qquad
\vec{v}_0=(1,-1),
\qquad
\vec{a}=(3,1).
$$

Substitute them into the formula:

$$
\vec{r}(t)=(0,0)+(1,-1)t+\frac{1}{2}(3,1)t^2.
$$

Now simplify each term.

The linear term is

$$
(1,-1)t=(t,-t).
$$

The quadratic term is

$$
\frac{1}{2}(3,1)t^2=\left(\frac{3}{2}t^2,\frac{1}{2}t^2\right).
$$

Now add the vectors:

$$
\vec{r}(t)=
(0,0)+(t,-t)+\left(\frac{3}{2}t^2,\frac{1}{2}t^2\right).
$$

So the components become

$$
x(t)=t+\frac{3}{2}t^2,
\qquad
y(t)=-t+\frac{1}{2}t^2.
$$

Therefore,

$$
\boxed{\vec{r}(t)=\left(t+\frac{3}{2}t^2,\,-t+\frac{1}{2}t^2\right)\ \text{m}.}
$$

---

## Step 4. Describe the trajectory

The motion is given parametrically by

$$
x(t)=t+\frac{3}{2}t^2,
\qquad
y(t)=-t+\frac{1}{2}t^2.
$$

This means both coordinates depend on time.

To understand the path better, let us calculate several points.

### At $$t=0$$

$$
x(0)=0+\frac{3}{2}\cdot 0^2=0
$$

$$
y(0)=-0+\frac{1}{2}\cdot 0^2=0
$$

So the body starts at

$$
(0,0).
$$

### At $$t=1$$

$$
x(1)=1+\frac{3}{2}\cdot 1^2=1+\frac{3}{2}=2.5
$$

$$
y(1)=-1+\frac{1}{2}\cdot 1^2=-1+0.5=-0.5
$$

So at $$t=1$$:

$$
(2.5,-0.5)
$$

### At $$t=2$$

$$
x(2)=2+\frac{3}{2}\cdot 4=2+6=8
$$

$$
y(2)=-2+\frac{1}{2}\cdot 4=-2+2=0
$$

So at $$t=2$$:

$$
(8,0)
$$

### At $$t=3$$

$$
x(3)=3+\frac{3}{2}\cdot 9=3+13.5=16.5
$$

$$
y(3)=-3+\frac{1}{2}\cdot 9=-3+4.5=1.5
$$

So at $$t=3$$:

$$
(16.5,1.5)
$$

Therefore, the particle starts at the origin, first goes slightly downward, then rises upward. The trajectory is a curved parabola-like path in the plane.

---

## Step 5. Calculate the work done by the force up to $$t=3\ \text{s}$$

For a constant force,

$$
W=\vec{F}\cdot \Delta \vec{r}.
$$

So first we need the displacement from $$t=0$$ to $$t=3$$.

We already found

$$
\vec{r}(3)=(16.5,1.5).
$$

And initially

$$
\vec{r}(0)=(0,0).
$$

Thus the displacement is

$$
\Delta \vec{r}=\vec{r}(3)-\vec{r}(0)=(16.5,1.5).
$$

Now compute the dot product with the force

$$
\vec{F}=(6,2).
$$

So,

$$
W=(6,2)\cdot (16.5,1.5).
$$

Multiply component by component:

$$
W=6\cdot 16.5 + 2\cdot 1.5.
$$

Calculate each term:

$$
6\cdot 16.5=99,
\qquad
2\cdot 1.5=3.
$$

Therefore,

$$
W=99+3=102\ \text{J}.
$$

Hence,

$$
\boxed{W=102\ \text{J}.}
$$

---

## Step 6. Check with the work-energy theorem

The work-energy theorem states:

$$
W=\Delta K=K(3)-K(0).
$$

So we now calculate the kinetic energy at the beginning and at $$t=3$$.

### Initial kinetic energy

The initial velocity is

$$
\vec{v}(0)=(1,-1).
$$

Its speed squared is

$$
v_0^2=1^2+(-1)^2=1+1=2.
$$

Now use

$$
K=\frac{1}{2}mv^2.
$$

Substitute $$m=2$$ and $$v_0^2=2$$:

$$
K(0)=\frac{1}{2}\cdot 2\cdot 2=2\ \text{J}.
$$

### Kinetic energy at $$t=3$$

From the velocity formula,

$$
\vec{v}(t)=(1+3t,-1+t).
$$

At $$t=3$$:

$$
\vec{v}(3)=(1+9,-1+3)=(10,2).
$$

Now compute the speed squared:

$$
v(3)^2=10^2+2^2=100+4=104.
$$

Then the kinetic energy is

$$
K(3)=\frac{1}{2}\cdot 2\cdot 104=104\ \text{J}.
$$

### Change in kinetic energy

$$
\Delta K=K(3)-K(0)=104-2=102\ \text{J}.
$$

So,

$$
\boxed{\Delta K=102\ \text{J}.}
$$

Since

$$
W=102\ \text{J}
\qquad \text{and} \qquad
\Delta K=102\ \text{J},
$$

we confirm that

$$
\boxed{W=\Delta K.}
$$

Therefore, the solution is fully consistent with the work-energy theorem.

---

## Final answers

$$
\boxed{\vec{a}(t)=(3,1)\ \text{m/s}^2}
$$

$$
\boxed{\vec{v}(t)=(1+3t,\,-1+t)\ \text{m/s}}
$$

$$
\boxed{\vec{r}(t)=\left(t+\frac{3}{2}t^2,\,-t+\frac{1}{2}t^2\right)\ \text{m}}
$$

$$
\boxed{W(0\to3)=102\ \text{J}}
$$

$$
\boxed{\Delta K=102\ \text{J}}
$$
