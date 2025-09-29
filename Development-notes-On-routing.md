**The proposed approach to routing in Kalix**

Easy calls based on the above:

- We just want 1 routing node. It should do lag + PWL.
- Make a dedicated node type for reach evaporation and rainfall, and exclude it from our routing node.
- For reasons discussed above, we will have temporal bias y=1 same as everyone else, which means that the reference flow is related to the *final* storage volume.
- The ideal option would be to have a Backward Euler approach to solving routing with x=0 and default #divisions=1

**Background**

The user specifies the travel time $t(q_r) \equiv dV/dq$ using a PWL function of the reference flow $q_r$. We can generalize the inflow bias by defining reference flow on a scale, $q_r \equiv q_{in} x + q_{out} (1-x)$. In this documentation, $t$ refers to the travel time per division, so you may have to divide the users inputs by #divisions as a preliminary step. Within each PWL segment, $t$ varies linearly with $q_r$ and we can write $t(q_r) = 2A_k q_r + B_k$. The relationship between volume and flow is found by integrating the previous equation, giving $V_f = A_k q_r^2 + B_k q_r + C_k$. Mass balance over the reach implies that $V_f = V_i + q_{in} - q_{out}$. 

**Initialization step**

Precompute a table of coefficients (A, B, C), resulting in one set of coefficients for each segment of the PWL and maybe an additional set to cover extrapolation upwards. Given the endpoints of each PWL segment $t_1 = 2 A q_1 + B$ and  $t_2 = 2 A q_2 + B$, then for that segment the coefficients are:
 
$A=\frac{1}{2} (t_2 - t_1)/(q_2 - q_1)$, 

$B = t_1-q_1(t_2-t_1)/(q_2-q_1)$, 

$C=V_1-A q_1^2 - B q_1$.

**Algorithm for $x=1$** 

In practice use the condition $|1-x|<1e-6$ to decide when to use this algorithm. In this case we have $q_r = q_{in}$. For each division, from top to bottom, perform the following steps.

1. Hunt the ABC table for the row where $q1 \le q_{in} \le q2$
2. Calculate the final volume directly
$V_f = A_k q_{in}^2 + B_k q_{in} + C_k$
3. And calculate $q_{out}$ using the mass balance equation 
$q_{out} = V_i + q_{in} - V_f$
4. So, a known problem is that the value of $V_f$ can be so large that it causes $q_{out}$ to go negative. I.e. the reach storage volume is supposed to be so big that it suck water up from downstream! Safeguard against this physical impossibility by performing the following corrections if $q_{out} < 0$:

$q_{out} = 0$

$V_f = V_i + q_{in}$

**Algorithm for $x \ne 1$**

If $x \ne 1$, we don’t immediately know where in the ABC table our solution will be. But we can solve for $q_r$ in each segment, and if $q1 \le q_{r} \le q2$, then we have found the right segment. (WILL THERE ALWAYS BE A SOLUTION? WHAT DOES IT MEAN IF THERE IS NOT?). For each division, from the top, perform the following steps. 

1. Take our parabolic function $V_f = A_k q_r^2 + B_k q_r + C_k$ and use $V_f = V_i + q_{in} - q_{out}$ and  $q_{out} = (q_r - q_{in} x)/(1-x)$ to eliminate $V_f$: 

$V_f = A_k q_r^2 + B_k q_r + C_k$

$0 = A_k q_r^2 + B_k q_r + C_k - V_i - q_{in} + q_{out}$

$0 = A_k q_r^2 + B_k q_r + C_k - V_i - q_{in} + (q_r - q_{in} x)/(1-x)$

$0 = A_k q_r^2 + B_k q_r + C_k - V_i - q_{in} + \frac{q_r}{1-x} - \frac{q_{in} x}{1-x}$

$0 = A_k q_r^2 + (B_k + \frac{1}{1-x}) q_r + C_k - V_i - q_{in}(1 + \frac{x}{1-x})$.

This results in a quadratic equation for $q_r$. Generally there are 0, 1, or 2 solutions. If there are two solutions of the quadratic equation ($q_{r+}$ and $q_{r-}$ resulting from + and - in the quadratic formula respectively), the $q_{r+}$ solution is the one which occurs on the positive slope of the parabolic (this is not necessarily the larger of the two solutions, but it is the one that comes from invoking + in the quadratic equation). Our volume must always increase with flow, and therefore the $q_{r+}$ solution is the only one we’re interested in. If there’s just one solution it means that the  $q_{r+}$ and $q_{r-}$ are the same value and we can still just think about $q_{r+}$. If there are zero solutions we know our solution isn’t in that segment.
To summarise, iterate through the segments and calculate $q_{r+}$ and stop when 

Now within each timestep, for each division we need to do the following:

1. For each row of coefficients:
    1. Solve this quadratic to get the value for the reference flow $q_r$ 
    $0 = A_k q_r^2 + (B_k + 1) q_r + (C_k - q_{in} - V_{i})$
    2. Use $q_r$ to calculate the outflow
     $q_{out} = (q_r - q_{in} x)/(1-x)$
    3. If $q_{out}$ is within the range applicable to that row, go to step “b”. Otherwise continue the for-each loop in step “a”.

2. Calculate the final volume 
$V_f = V_i + q_{in} - q_{out}$

3. Handle any mass-balance errors as discussed elsewhere.

**What about our reach rainfall evaporation node?**

- Net evaporation: $V_{NE} = (D_E-D_R)\ A(q)$ where $A(q)$ is the reach area at the current flow rate. We should identify $q=q_{in}$ because it is as valid as $q_{out}$ but has simpler math. Users can define $A(q)$ using a PWL table.
- Downstream flow: $q_{out} = q_{in} - V_{NE}$