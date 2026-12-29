# ParabolicMotionSimulator

Plots the trajectory of a projectile and the curve formed by the peak points for all launch angles at the same speed.

![Projectile motion](projectile_plot.png)

## Physics

For launch speed v₀ and angle θ, without air resistance, the highest point is at

x = v₀² sin(2θ) / (2g),  y = v₀² sin²(θ) / (2g)

As θ varies from 0 to π, these points form an ellipse with center (0, v₀²/4g) and semi-axes v₀²/2g (horizontal) and v₀²/4g (vertical).

The example uses v₀ = 10 m/s, θ = 45° and g = 10 m/s² for simplicity.

## How to run

```bash
git clone https://github.com/Ronanasr/ParabolicMotionSimulator.git
cd ParabolicMotionSimulator
pip install numpy matplotlib jupyterlab
jupyter lab ParabolicMotionSimulator.ipynb
```

## License

MIT License, see [LICENSE](LICENSE).
