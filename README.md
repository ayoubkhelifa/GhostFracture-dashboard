# GhostFracture-dashboard
"A physics-guided decision-support dashboard for hydraulic fracturing operations — combines real-time geomechanics inputs (stress contrast, Young's modulus) with petrophysical well log analysis (Archie's equation, density-neutron porosity) to flag closure, screenout, and height-growth risks, and generate prioritized engineering recommendations."

# GhostFracture 👻

**A physics-guided, rule-based decision-support dashboard for hydraulic fracturing operations.**

GhostFracture combines real-time geomechanics inputs and petrophysical well log analysis to flag closure, screenout, and height-growth risks during hydraulic fracturing stages — and generates prioritized, physics-justified engineering recommendations.

🏆 Top 10 finalist, Ignite Algeria

---

## What it does

- **Well log analysis** — processes standard logging curves (GR, resistivity, RHOB, NPHI, DT) and classifies formations (shale, sandstone, limestone, dolomite, reservoir zones) across multiple wells in Algerian basins (Berkine, Ahnet, Ghadames, Hassi-Messaoud, In-Amenas).
- **Petrophysical calculations** — computes porosity (density-neutron crossplot) and water saturation using Archie's equation.
- **Fracturing risk diagnostics** — evaluates closure risk, screenout probability, and fracture height growth from geomechanics inputs (stress contrast, Young's modulus, Poisson's ratio) and treatment design parameters (pump rate, proppant concentration, fluid type/viscosity).
- **Engineering action plan** — generates prioritized recommendations (e.g. pump rate adjustment, fluid system change, proppant loading correction) with the physics basis and expected impact for each.
- **Predicted outcomes** — estimates risk reduction, production increase, and cost savings per stage.

## Tech stack

- **Streamlit** — dashboard framework and UI
- **Plotly** — interactive visualizations
- **Pandas / NumPy** — data processing and petrophysical calculations

## Running locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Notes

This is a prototype built for a hackathon (Ignite Algeria). The engineering logic (Archie's equation, density-neutron porosity, stress-contrast-based fracture containment) is based on standard petrophysical and geomechanics methods; well log data is synthetically generated per formation for demonstration purposes rather than sourced from real field logs.

## Author

Built by Adel KHELIFA as part of the Innovation Team at Student Energy.
