# Kinematic limits

TOPP with velocity and acceleration limits.

<pre>
import TOPPbindings
import TOPPpy
import string
from pylab import *
from numpy import *

# Define the trajectory and the constraints
trajectorystring = "2 \n 2\n 1 1 0 1\n 0 2 0 -1\n 3\n 2\n 11 13 6 0.1666666666666\n -4 -10 -6 0.5"
vmax = array([10,10]) # Velocity limits
amax = array([15,10]) # Acceleration limits
constraintstring = str(0.01) + "\n" # Time step for the discretization
constraintstring += string.join([str(v) for v in vmax]) + "\n"
constraintstring += string.join([str(a) for a in amax])

# Run TOPP
x = TOPPbindings.TOPPInstance(None,"KinematicLimits",constraintstring,trajectorystring);
ret = x.RunComputeProfiles(0,0)
x.ReparameterizeTrajectory()
x.WriteProfilesList()
x.WriteSwitchPointsList()

# Plotting
ion()
profileslist = TOPPpy.ProfilesFromString(x.resprofilesliststring)
switchpointslist = TOPPpy.SwitchPointsFromString(x.switchpointsliststring)
TOPPpy.PlotProfiles(profileslist,switchpointslist,4)
x.WriteResultTrajectory()
traj1 = TOPPpy.PiecewisePolynomialTrajectory.FromString(x.restrajectorystring)
traj0 = TOPPpy.PiecewisePolynomialTrajectory.FromString(trajectorystring)
dtplot = 0.01
TOPPpy.PlotKinematics(traj0,traj1,dtplot,vmax,amax)
</pre>

# Torque limits

TOPP with velocity and torque limits (requires OpenRAVE).

