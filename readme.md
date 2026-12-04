\# wa-exploration-db



Drillhole data from the Paterson region of WA → cleaned in Python → loaded into a SQLite database → 3D geological model in GemPy.



Still a work in progress (see the to-do list at the bottom).



!\[3D model](images/model\_3d.png)



\## Quick links



\*\*Notebooks\*\*



| Notebook | GitHub | nbviewer (faster, better rendering) |

|---|---|---|

| 01 – Explore and filter | \[view](notebooks/01\_explore\_and\_filter.ipynb) | \[open](https://nbviewer.org/github/samayakchakma/wa-exploration-db/blob/main/notebooks/01\_explore\_and\_filter.ipynb) |

| 02 – Clean and build database | \[view](notebooks/02\_clean\_and\_database.ipynb) | \[open](https://nbviewer.org/github/samayakchakma/wa-exploration-db/blob/main/notebooks/02\_clean\_and\_database.ipynb) |

| 03 – GemPy 3D model | \[view](notebooks/03\_gempy\_model.ipynb) | \[open](https://nbviewer.org/github/samayakchakma/wa-exploration-db/blob/main/notebooks/03\_gempy\_model.ipynb) |



\*\*Interactive 3D models\*\* (open in your browser, then drag to rotate and scroll to zoom)



\- \[Plotly model: surfaces, drillholes and intrusives](https://htmlpreview.github.io/?https://github.com/samayakchakma/wa-exploration-db/blob/main/outputs/mt\_sears\_3d\_plotly.html)

\- \[PyVista model: surfaces and drillholes](https://htmlpreview.github.io/?https://github.com/samayakchakma/wa-exploration-db/blob/main/outputs/mt\_sears\_3d\_pyvista.html)



If a link is slow or blank, download the file from the \[`outputs`](outputs/) folder and open it in a browser.



\## About the data



The data is the Paterson drillhole database from Geoscience Australia (Roach, 2009, GA Record 2009/031), about 6,500 holes across the Paterson region. That's way too spread out for one model, so I picked one compact area: \*\*Mt Sears\*\*, an old uranium prospect drilled by the Idemitsu/Uranerz JV, at around 22.26° S, 122.31° E.



\- 249 holes, 248 with geology logs

\- 902 logged intervals

\- about 9 × 9.5 km



\## What each notebook does



1\. \*\*Explore and filter:\*\* went through the whole dataset, found some data issues (the same project spelled two ways, a couple of holes with bad coordinates), picked Mt Sears and filtered to it.

2\. \*\*Clean and build database:\*\* filled in missing hole types, grouped the rock units, worked out cover thickness (depth to bedrock) for each hole, and built the SQLite database (`collar`, `geology`, `rock\_codes`) with some SQL queries.

3\. \*\*GemPy model:\*\* pulled the unit contacts out of the drillhole logs, converted them to x/y/z (angled holes need trig), built the model in GemPy, and added topography from the collar elevations.



\## Model units (top to bottom)



\- \*\*Cainozoic:\*\* sand, alluvium, duricrust

\- \*\*Permian:\*\* Paterson Formation

\- \*\*Rudall Complex\*\*

\- \*\*Throssell Range Group\*\*



The Rudall is older but sits on top of the Throssell in 22 holes, so there's a thrust. It dips about 13° to the southwest. The cover on top is basically flat and pretty thin: the Permian is only about 6 m thick on average and missing in a lot of holes.



\## Pictures



| Cross-section | Geological map |

|---|---|

| !\[](images/section\_ew.png) | !\[](images/geological\_map.png) |



\## Running it



```

pip install pandas numpy matplotlib scipy scikit-image gempy gempy\_viewer "pyvista\[jupyter]" trame-pyvista plotly jupyterlab

```



Run the notebooks in order (01 → 02 → 03). Paths are relative to the `notebooks` folder.



\## To do



\- \[ ] Notebook 4: export tables for Power BI

\- \[ ] Power BI dashboard (cover thickness map, drilling stats)

\- \[ ] `requirements.txt`

\- \[ ] Maybe add the Miles Ridge holes next door to make the model bigger

