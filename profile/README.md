# Inkfish Labs

### A little more science, a little less boilerplate.

We build practical tools for experimental science, so you can spend less time wrestling with code and more time understanding your results.

## Our projects

- **[OctoPy](https://github.com/Inkfish-Labs/OctoPy)** — Python tools for working with measurements and uncertainties, fitting data, and creating clear, publication-ready plots.
- **[Inklets](https://github.com/Inkfish-Labs/Inklets)** — a VS Code sidebar for finding and inserting plotting calls and symbols while you work.

## Get started with OctoPy

```bash
python -m pip install inkfish-octopy
```

```python
from octopy import Measurement

pressure = Measurement.from_pm(2_000_000, 100_000)
print((pressure * 2).to_string(unit="Pa", prefix="mega"))
# 4.0 ± 0.2 MPa
```

## Explore

- [Visit the Inkfish Labs website](https://inkfish-labs.github.io)
- [Read the documentation](https://inkfish-labs.github.io/docs/)
- [Browse examples](https://inkfish-labs.github.io/examples/)