# Trajectory string

# Constraints string

The system is assumed to be of dimension _n_. 

## KinematicLimits

The acceleration and velocity limits are assumed to be symmetrical.

<pre>discrtimestep
vmax0 vmax1 ... vmax(n-1)
amax0 amax1 ... amax(n-1)
</pre>

## TorqueLimitsRave

The velocity limits are assumed to be symmetrical.

<pre>discrtimestep
vmax0   vmax1   ... vmax(n-1)
taumin0 taumin1 ... taumin(n-1)
taumax0 taumax1 ... taumax(n-1)</pre>

## QuadraticConstraints

The velocity limits are assumed to be symmetrical.

<pre>discrtimestep
vmax0   vmax1   ... vmax(n-1)
taumin0 taumin1 ... taumin(n-1)
taumax0 taumax1 ... taumax(n-1)</pre>


