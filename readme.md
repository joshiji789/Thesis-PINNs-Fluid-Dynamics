# Investigation of Low and High-Speed Fluid Dynamics Problems
For centuries, people have extensively studied the partial di↵erential equations that describe fluid behaviour.
However, solving them for high-speed fluid dynamics problems with complex conditions and high-dimensional domains
remains an immense mathematical and computational challenge. In this work, we have employed physics-informed neural networks (PINNs)
to solve a few fluid dynamics problems at low and high speeds. For low-speed fluid dynamics problems, we deal with a 1D heat conduction equation
and a few cases of simplified Navier-Stokes (N-S) equations, such as a lid-driven cavity, Hagen Poiseuille equation, 
and 2D Burger’s equations by solving the nonlinear partial differential equations (PDEs).
Solving the low-speed fluid dynamics problem aims to understand the working of the solution method based on PINNs and how the hyper-parameters can affect the results.

For the high-speed fluid dynamics, we deal with the one-dimensional and two-dimensional compressible Euler equations, where our main objective is to obtain shock capturing
using the proposed PINN method. This work shows that in high-speed fluid dynamics problems, shock capturing is difficult and inaccurate near discontinuity
when using traditional PINN methods. We have then used some modified methods, such as weighted physics-informed neural networks
and domain extension physics-informed neural networks (W-PINNs-DE), which can improve the accuracy of the solutions. Later, we understand and apply the entropy equation
and positivity conditions for density and pressure in the physics-informed model. Such models use fundamental PDEs along with entropy conditions as a total loss
function for training purposes. This helps in building the model to solve the problems across the discontinuity, like an oblique and normal shock.
Similarly, a much more complex two-dimensional, inviscid, steady problem of shock-reflection at an inlet Mach number of 2.9 is solved using the same method.

### 2D Burgers Equation
<img width="1277" height="690" alt="2DBurgersEquation" src="https://github.com/user-attachments/assets/78791881-f081-4b07-abfa-18cde5a0d975" />

### Single Contact Discontinuity
<img width="1247" height="712" alt="1SingleContactSingluarltiy" src="https://github.com/user-attachments/assets/ca021af1-92ad-4eb8-ada0-f7a1e4b2f76d" />
<img width="1246" height="707" alt="2SingleContactSingluarltiy" src="https://github.com/user-attachments/assets/0f59f587-52b6-42fb-a76d-5e2bdcdfc842" />
<img width="1247" height="712" alt="3SingleContactSingluarltiy" src="https://github.com/user-attachments/assets/3dd48ae5-d430-417d-8d74-cfc488ef962e" />
