# Trajectory string

# Constraints string

The system is assumed to be of dimension _n_. 

## KinematicLimits

The acceleration and velocity limits are assumed to be symmetrical.

<pre>discrtimestep
vmax[0] vmax[1] ... vmax[n-1]
amax[0] amax[1] ... amax[n-1]
</pre>

## TorqueLimitsRave

The velocity limits are assumed to be symmetrical.

<pre>discrtimestep
vmax[0]   vmax[1]  ...  vmax[n-1]
taumin[0] taumin[1] ... taumin[n-1]
taumax[0] taumax[1] ... taumax[n-1]
</pre>

## QuadraticConstraints

The velocity limits are assumed to be symmetrical. It is assumed that there _m_ constraints of the form
ai sddot + bi sdot^2 + ci <= 0 for 0 <= i <= m-1, and that the trajectories has been discretized into _T_ time steps.

<pre>discrtimestep
vmax[0]  vmax[1] ...  vmax[n-1]
a[0,0]   a[0,1]  ...  a[0,m-1]
b[0,0]   b[0,1]  ...  b[0,m-1]
c[0,0]   c[0,1]  ...  c[0,m-1]
...
a[T-1,0] a[T-1,1] ... a[T-1,m-1]
b[T-1,0] b[T-1,1] ... b[T-1,m-1]
c[T-1,0] c[T-1,1] ... c[T-1,m-1]
</pre>


