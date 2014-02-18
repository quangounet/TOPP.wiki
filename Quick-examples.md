<pre>
import sys
sys.path.append('..')

import TOPPbindings
import TOPPpy
import time
import string
from pylab import *
from numpy import *

ion()

# Define the trajectory and the constraints
trajectorystring = "2 \n 2\n 1 1 0 1\n 0 2 0 -1\n 3\n 2\n 11 13 6 0.1666666666666\n -4 -10 -6 0.5" # Piecewise polynomial trajectory
vmax = array([10,10]) # Velocity limits
amax = array([15,10]) # Acceleration limits
t0 = time.time()
constraintstring = str(0.005) + "\n";
constraintstring += string.join([str(v) for v in vmax]) + "\n"
constraintstring += string.join([str(a) for a in amax])

# Run TOPP
t1 = time.time()
x = TOPPbindings.TOPPInstance(None,"KinematicLimits",constraintstring,trajectorystring);
t2 = time.time()
ret = x.RunComputeProfiles(0,0)
t3 = time.time()

if(ret == 1):
    x.ReparameterizeTrajectory()

t4 = time.time()

# Plot MVC and profiles
x.WriteProfilesList()
x.WriteSwitchPointsList()
profileslist = TOPPpy.ProfilesFromString(x.resprofilesliststring)
switchpointslist = TOPPpy.SwitchPointsFromString(x.switchpointsliststring)
TOPPpy.PlotProfiles(profileslist,switchpointslist,4)


# Plot trajectories
if(ret == 1):
    x.WriteResultTrajectory()
    traj1 = TOPPpy.PiecewisePolynomialTrajectory.FromString(x.restrajectorystring)
    traj0 = TOPPpy.PiecewisePolynomialTrajectory.FromString(trajectorystring)
    dtplot = 0.01
    TOPPpy.PlotKinematics(traj0,traj1,dtplot,vmax,amax)

</pre>