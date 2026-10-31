# Getting started

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Prerequisites

Use the Python route for the simplest example. The C++ solution is documented for Visual Studio 2022 and C++20. These are educational models, not an operational network-planning service.

## First useful path

1. Create a Python environment and install the sample's dependencies.
2. Review the default parameters in PST_C03.py, then run the scenario.
3. Inspect the generated table and plot, keeping the exact input settings with any result you quote.

Run from the cloned repository root unless a command changes directory:

~~~powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install numpy matplotlib
python PST_C03.py
~~~

[Read the complete source README](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/README.md) before changing versions, configuration or input data.

## Before running anything

Different C01-C04 modules model different systems and produce separate outputs. Check output-name restrictions and the C04 assumptions in the guide; do not silently reinterpret a saved plot as a real-network measurement.
