# HEAT_EQN_PINN
Solved and simulated Heat equation solution with PINN

# Gears
DeepXDE
PyTorch
Matplotlib

# Why PINN
Solving a ODE or PDE with conventional numerical methods requires huge comutational cost especially, when non-linearity increases.
It may produce accurate data but in case of visualizing the data we sometimes don't need that level of accuracy. Also in practical scenarios there exists too much non-linearity which may produce unstable results while computing in conventional way like FDM, FEM, FVM.
PINN resolves this issue with ease. Instead of relying on numeric comutation, It calculates the residual by passing hyper parameters with Boundary conditions and Initial conditions. then it tries to achive minimun loss. 
The accuracy is totally subjective. there are errors in numerical methods too, depending on the Sample rate although that is very low. Compared to that PINN overcomes the tradeoffs which is apperently faced by the conventional method with ~10^-5 ordered error cost. 
