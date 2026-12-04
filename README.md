# Photonic interferometer: the building block of photonic quantum computing

Through Digital Catapult's [Quantum Technology Access Programme](https://www.digicatapult.org.uk/programmes/programme/quantum-technology-access-programme/), Neptune NewSpace worked with [ORCA Computing](https://orcacomputing.com), whose quantum processors are photonic. Photonic processors are built from networks of beam splitters and phase shifters. The smallest such network is the Mach–Zehnder interferometer.

This is a small, verified simulation of one interferometer.

![fringes](figures/mzi_fringes.png)

## Model

The photon is in dual-rail encoding: one photon, two optical paths. Each optical element is a 2×2 unitary:

$$
BS = \frac{1}{\sqrt2}\begin{pmatrix}1 & i\\ i & 1\end{pmatrix},\qquad
PS(\varphi) = \begin{pmatrix}e^{i\varphi} & 0\\ 0 & 1\end{pmatrix},\qquad
U(\varphi) = BS\cdot PS(\varphi)\cdot BS
$$

A photon entering one port is detected at the outputs with probabilities $\cos^2(\varphi/2)$ and $\sin^2(\varphi/2)$. Sweeping $\varphi$ traces the interference fringe.

## Checks

- **Unitarity:** $U^\dagger U = I$.
- **Probability conservation:** the output probabilities sum to 1 at every phase.
- **Closed form:** the matrix result matches $\cos^2(\varphi/2)$.
- **Shot noise:** a Monte Carlo of 1,000 single-photon detections per phase reproduces the fringe within shot-noise error bars, with fringe visibility 1.000 for ideal components.

## Run it

```bash
python src/mzi.py --out figures
```

## Extending it

A universal $N$-mode linear-optical processor is a mesh of these 2×2 blocks (the Reck or Clements decomposition). Adding component loss and imperfect splitting ratios would show how visibility, and therefore gate fidelity, degrades in real hardware.

## Licence

MIT. See [LICENSE](LICENSE).
