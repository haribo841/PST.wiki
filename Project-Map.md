# Project map and checks

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Source layout

The following entries were present in the inspected source snapshot. Build caches, generated output and personal/private archive names are not advertised as product components.

| Location | Entry type |
| --- | --- |
| [.gitattributes](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/.gitattributes) | Versioned file |
| [.gitignore](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/.gitignore) | Versioned file |
| [ConsoleApplication1.cpp](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/ConsoleApplication1.cpp) | Versioned file |
| [ConsoleApplication1.sln](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/ConsoleApplication1.sln) | Versioned file |
| [ConsoleApplication1.vcxproj](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/ConsoleApplication1.vcxproj) | Versioned file |
| [ConsoleApplication1.vcxproj.filters](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/ConsoleApplication1.vcxproj.filters) | Versioned file |
| [LICENSE](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/LICENSE) | Versioned file |
| [PST_C01.cpp](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C01.cpp) | Versioned file |
| [PST_C01.h](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C01.h) | Versioned file |
| [PST_C02.cpp](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C02.cpp) | Versioned file |
| [PST_C02.h](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C02.h) | Versioned file |
| [PST_C03.cpp](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C03.cpp) | Versioned file |
| [PST_C03.h](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C03.h) | Versioned file |
| [PST_C03.py](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C03.py) | Versioned file |
| [PST_C032.py](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C032.py) | Versioned file |
| [PST_C033.py](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C033.py) | Versioned file |
| [PST_C04.cpp](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C04.cpp) | Versioned file |
| [PST_C04.h](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C04.h) | Versioned file |
| [PST_C04.py](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C04.py) | Versioned file |
| [PST_C042.py](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C042.py) | Versioned file |
| [PST_C043.py](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/PST_C043.py) | Versioned file |
| [README.md](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/README.md) | Versioned file |
| [alternative_scenarios.py](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/alternative_scenarios.py) | Versioned file |
| [docs](https://github.com/haribo841/PST/tree/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/docs) | Directory |
| [teletraffic.py](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/teletraffic.py) | Versioned file |
| [tests](https://github.com/haribo841/PST/tree/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/tests) | Directory |
| [traffic_range.h](https://github.com/haribo841/PST/blob/74b1820cba82b2fcb72f5d99256b44c92d9a9b53/traffic_range.h) | Versioned file |

## Checks and evidence

The Python regression command and C++ runner are documented separately. Numerical agreement with the supplied cases does not validate all assumptions for an engineering decision.

The repository documents these check commands:

~~~powershell
python -m pip install numpy matplotlib pandas
python -m unittest discover -s tests -v
~~~

This wiki publication verifies documentation structure and references. It does not rerun the entire application or claim that old source, installer packages, external datasets, model weights or credentials were validated.

## Boundaries

Different C01-C04 modules model different systems and produce separate outputs. Check output-name restrictions and the C04 assumptions in the guide; do not silently reinterpret a saved plot as a real-network measurement.
