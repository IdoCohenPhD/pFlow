# Stable Explicit p-Laplacian Flows

Code repository for **["Stable Explicit p-Laplacian Flows Based on Nonlinear Eigenvalue Analysis"](https://doi.org/10.1007/978-3-030-22368-7_25)**
by [Ido Cohen](https://idocohen.co.il/), Adi Falik and [Guy Gilboa](https://guygilboa.net.technion.ac.il/),
Technion – Israel Institute of Technology. Published in *Scale Space and Variational Methods in Computer Vision* (SSVM 2019),
Lecture Notes in Computer Science, pp. 315–327.
[Download](https://github.com/IdoCohenPhD/pFlow/archive/refs/heads/master.zip)

This MATLAB code evolves the $`p`$-Laplacian gradient flow with an **explicit** scheme, and compares a
**fixed time step**, bounded by the largest eigenvalue of the discrete operator, with an **adaptive time step**
derived from nonlinear eigenvalue analysis. The adaptive step stays stable while taking much larger steps,
so the flow reaches its final state in far fewer iterations.

<p align="center"><img src="images/flow_snapshots.png" width="800" /></p>
<p align="center"><em>The p-Laplacian flow (p = 1.5) of <code>lena.jpg</code> at several times.</em></p>

---

## Method

**1. The $`p`$-Laplacian flow.** For an image $`f`$ with zero mean,

```math
u_t = \Delta_p u = \mathrm{div}\left( |\nabla u|^{p-2} \nabla u \right), \qquad u(0) = f ,
```

which is the gradient flow of the energy

```math
J(u) = \frac{1}{p} \int |\nabla u|^p \, dx = -\frac{1}{p} \langle \Delta_p u, u \rangle .
```

The scripts use $`p = \frac{2n-1}{n}`$ with $`n = 2`$, that is $`p = 1.5`$.

**2. Explicit scheme.** Both scripts iterate the forward-Euler step

```math
u_{k+1} = u_k + \Delta t_k \, \Delta_p u_k .
```

**3. Fixed time step.** The step is bounded by the largest eigenvalue of the discrete operator,

```math
\Delta t = \frac{1}{\lambda_{\max}}, \qquad \lambda_{\max} = \left(\sqrt{8}\right)^{p} h^{\,p-2},
```

where $`h = 10^{-3}`$ is the smallest gradient magnitude that is resolved. Since $`p < 2`$, small gradients make
$`\lambda_{\max}`$ large, so the stable step is very small.

**4. Adaptive time step.** At each iteration the step is set from the nonlinear eigenvalue estimate of the current state:

```math
\lambda_k = \frac{\lVert \Delta_p u_k \rVert^2}{\langle \Delta_p u_k, u_k \rangle}, \qquad \Delta t_k = -\frac{1}{\lambda_k} .
```

If $`u_k`$ is an eigenfunction, $`\Delta_p u_k = \lambda_k u_k`$, this step sends it exactly to zero. In general the step
adapts to the current state. In the example below it starts at about 2.6 and decreases to about 0.014 as the flow evolves,
always larger than the fixed step $`1/\lambda_{\max} \approx 0.0066`$. Its median is about 6.5 times the fixed step.

**5. Stopping rule.** Both scripts stop once the energy falls below the level of the resolution threshold:

```math
J(u_k) < J_{\min} = \frac{\left(\sqrt{8}\right)^{p} h^{p} N}{p},
```

where $`N`$ is the number of pixels.

---

## Results

<p align="center"><img src="images/energy_decay.png" width="900" /></p>

Energy $`J(u)`$ of the flow of `lena.jpg` with $`p = 1.5`$:

- **(a) Energy versus time.** Both schemes show the same decay. The adaptive curve lies somewhat higher,
  the accuracy cost of its larger steps.
- **(b) Energy versus iterations.** The adaptive step reaches $`J_{\min}`$ after about 72,500 iterations.
  The fixed step needs about 300,000 iterations just to reach $`t = 2000`$, where its energy is still about 460.
  To reach $`J = 10^3`$, the fixed step takes about 13 times as many iterations as the adaptive step.

These figures were produced with a line-by-line Python re-implementation of the two scripts and the
`lapi`, `grad` and `div` functions, not with MATLAB itself.

---

## Requirements

- MATLAB.
- Image Processing Toolbox, for `rgb2gray`.

## Directory tree

```
pFlow
├── pArbitraryInitialConditionAdaptiveTimeStep.m   # p-flow with the adaptive time step Δt_k = -1/λ_k
├── pArbitraryInitialConditionFixedTimeStep.m      # p-flow with the fixed time step Δt = 1/λ_max
├── lapi.m                                         # discrete p-Laplacian Δ_p u
├── grad.m                                         # forward-difference gradient
├── div.m                                          # backward-difference divergence (adjoint of grad)
├── lena.jpg                                       # test image
└── images/                                        # figures used in this README
```

## Run algorithm

Run the scripts from the repository root:

```matlab
% Adaptive time step
pArbitraryInitialConditionAdaptiveTimeStep

% Fixed time step
pArbitraryInitialConditionFixedTimeStep
```

Each script runs the flow until the stopping rule is met and then plots $`J(u)`$ against time on a logarithmic scale.

Main parameters, set at the top of each script:

| Parameter | Meaning |
|-----------|---------|
| `n` | Sets $`p = (2n-1)/n`$. The default $`n = 2`$ gives $`p = 1.5`$. |
| `hth` | Resolution threshold $`h`$, used for $`\lambda_{\max}`$ and $`J_{\min}`$. |

## Citation

If you find our work useful, please cite our paper:

```bibtex
@InProceedings{cohen2019stable,
  author    = {Cohen, Ido and Falik, Adi and Gilboa, Guy},
  title     = {Stable Explicit p-Laplacian Flows Based on Nonlinear Eigenvalue Analysis},
  booktitle = {Scale Space and Variational Methods in Computer Vision},
  series    = {Lecture Notes in Computer Science},
  pages     = {315--327},
  year      = {2019},
  publisher = {Springer International Publishing},
  doi       = {10.1007/978-3-030-22368-7_25}
}
```

Feel free to open issues here or contact me via the e-mail on my personal page.
