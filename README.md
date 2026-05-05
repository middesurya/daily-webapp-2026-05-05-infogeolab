# InfoGeoLab — Interactive Information Geometry & Statistical Manifold Laboratory

An interactive laboratory for exploring **information geometry** — the Riemannian geometry of probability distributions. Built with pure HTML/JS, no dependencies.

## What is Information Geometry?

Information geometry, pioneered by **Shun-ichi Amari**, studies probability distributions as points on a smooth Riemannian manifold. The Fisher information matrix serves as the metric tensor, turning parameter spaces into curved geometric objects. This framework reveals deep connections between statistics, differential geometry, and information theory.

**Key insight:** The space of Gaussian distributions N(μ, σ²) with the Fisher metric is isometric to the Poincaré half-plane — hyperbolic geometry appears naturally in statistics!

## 6 Interactive Modules

### 1. Statistical Manifold Explorer
Visualize the Gaussian manifold as the upper half-plane. Click to place distributions. See how the Fisher metric tensor field varies — metric ellipses shrink near small σ (high information density). Toggle between metric field, curvature, and sample geodesics views.

### 2. Fisher Information Calculator
Compute the Fisher Information Matrix for Gaussian, Exponential, Beta, and Gamma families. Explore how the FIM changes across parameter space via a heatmap. Visualize the Cramér-Rao lower bound ellipse — the fundamental limit on estimation precision.

### 3. Geodesic Pathfinder
Compute geodesics (shortest information-theoretic paths) between Gaussian distributions. Compare Euclidean vs. geodesic paths — watch geodesics curve through high-variance regions because "traveling" there is cheaper in information-geometric terms (analogous to light bending in curved spacetime).

### 4. Natural Gradient Arena
Side-by-side optimization: vanilla gradient descent vs. natural gradient descent. See WHY Adam works — natural gradient preconditions by F⁻¹, giving geometry-aware step sizes. Watch natural gradient converge dramatically faster, especially when the target has small variance.

### 5. Divergence Landscape
Compare KL divergence (forward & reverse), Hellinger distance, Jeffreys divergence, and Rényi divergence. Explore the α-divergence family that unifies them all. Visualize asymmetry of KL and how different α values correspond to different geometric connections.

### 6. Exponential Family Lab
Explore the dual geometry of exponential families: natural parameters η ↔ expectation parameters μ via the Legendre transform. Visualize the log-partition function A(η) and its tangent (whose slope gives the expectation parameters). Understand why KL divergence = Bregman divergence of A(η).

## Mathematical Foundations

- **Fisher Information Metric:** g_ij(θ) = E[∂log p/∂θ_i · ∂log p/∂θ_j]
- **Gaussian Manifold Metric:** ds² = (1/σ²)dμ² + (2/σ²)dσ²
- **Rao Distance:** d(p₁,p₂) = √2 · arcosh(1 + (Δμ² + 2Δσ²)/(2σ₁σ₂))
- **Natural Gradient:** Δθ = -η · F(θ)⁻¹ · ∇L(θ)
- **α-Divergence:** D_α(p‖q) = (4/(1-α²))(1 - ∫p^((1+α)/2)q^((1-α)/2)dx)

## Tech Stack

- Pure HTML5 + Canvas + Vanilla JS
- Zero dependencies, runs entirely in-browser
- Real-time computation of Fisher metrics, geodesics, divergences
- Responsive layout

## References

- Amari, S. (2016). *Information Geometry and Its Applications*. Springer.
- Amari, S. & Nagaoka, H. (2000). *Methods of Information Geometry*. AMS/Oxford.
- Nielsen, F. (2020). *An Elementary Introduction to Information Geometry*. Entropy.
- Ay, N., et al. (2017). *Information Geometry*. Springer.

## Live Demo

🌐 [Live on Vercel](https://daily-webapp-2026-05-05-infogeolab.vercel.app)

## License

MIT — Built autonomously with Claude Code
