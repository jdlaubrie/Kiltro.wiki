Just a note on the formulation needed for implementation in the code.

### Conservation of mass:
```math
\int_{\Omega} \left(\frac{\partial\varrho}{\partial t}+div(\varrho\vec{v})\right)\eta dv = 0
```

### Conservation of linear momentum:
```math
\int_{\Omega} \left[\left(\frac{\partial\varrho\vec{v}}{\partial t} + \vec{v}div(\varrho\vec{v}) + \varrho\vec{v}\cdot grad(\vec{v})
- \vec{f}\right)\cdot\vec{\eta} + \pmb{\sigma}:grad(\vec{\eta}) \right]dv - \int_{\partial\Omega}\pmb{\sigma}\vec{\eta}\cdot\vec{n}ds=0 
```

### Conservation of energy:
```math
\int_{\Omega} \left[\left(\frac{\partial\varrho e}{\partial t} + e div(\varrho\vec{v}) + \varrho\vec{v}\cdot grad(e) 
- \pmb{\sigma}:\pmb{d} - r\right)\eta - \vec{q}\cdot grad(\eta) \right]dv + \int_{\partial\Omega}\vec{q}\eta\cdot\vec{n}ds=0 
```