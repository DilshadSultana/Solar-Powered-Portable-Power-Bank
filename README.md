# Solar-Powered Portable Power Bank

**Project type:** Undergraduate coursework and experimental prototype  
**Course:** ESE 3202  
**Area:** Solar energy and applications

## Overview

This project documents the construction and experimental evaluation of a portable solar-powered power bank. The prototype combines a small photovoltaic panel, lithium-ion cells, a USB Type-C power-bank module, a Schottky diode and an LED indicator.

The repository currently contains the submitted laboratory report and photographs of the components and experimental setup. The numerical observations and calculations are documented in the report; a separate machine-readable raw measurement dataset and analysis scripts are not currently included. The project is therefore presented as a documented experimental coursework project, not as a fully reproducible data-analysis package.

## Objectives

- Construct a portable solar-powered charging prototype.
- Examine its operation under the flat and inclined panel arrangements described in the report.
- Record and discuss light-intensity, battery-percentage and electrical-output observations.

## Main components documented in the report

- Yaluosi 99 × 69 mm mini polycrystalline solar panel
- Stanford 18650 lithium-ion cells
- USB Type-C power-bank module
- Schottky diode
- Red LED and 100 Ω resistor
- Four-cell battery holder and connecting wires

Component descriptions are transcribed from the submitted report and have not been independently verified against manufacturer datasheets.

## Experimental work documented

The report describes sunlight observations over three days, light-intensity readings, battery-percentage observations, circuit output voltage/current readings, and a component cost estimate. It identifies a lux meter for light measurement and the Ampere smartphone application for voltage/current observations.

The measurement method and instrument limitations should be considered when interpreting the results. In particular, smartphone-reported electrical values should not be treated as calibrated laboratory measurements unless independently checked against suitable instruments.

## Repository contents

```text
README.md
report/
  Lab-Report-ESE3202.odt
images/
  components/
  experimental-setup/
```

The `images/` directory contains photographs of the prototype components, assembly and experimental arrangements.

## Reproduction status

The original report is provided for inspection. The raw time-series dataset, a data dictionary, and scripts for regenerating plots and calculations are not currently part of this repository. These materials should be added before claiming full numerical reproducibility.

For the submitted methodology, observations, calculations, discussion and references, see [the laboratory report](report/Lab-Report-ESE3202.odt).
