wa-exploration-db



drillhole data from the Paterson region in WA -> cleaned it in python -> put it in a sqlite database -> made a 3d geological model with gempy



still working on it lol (see todo at the bottom)



3d model



what it is



the dataset is the Paterson drillhole database from Geoscience Australia (Roach, 2009, GA Record 2009/031). its about 6,500 holes all over the Paterson region so i picked one compact area to model: Mt Sears, an old uranium prospect (Idemitsu/Uranerz JV), around 22.26 S, 122.31 E



249 holes, 248 with geology logs

902 logged intervals

about 9 x 9.5 km

notebooks

01\_explore\_and\_filter - looked through the whole dataset, found some data issues (same project spelled 2 ways, a couple of holes with bad coordinates etc), picked mt sears and filtered to it

02\_clean\_and\_database - cleaned stuff up, grouped the rock units, worked out cover thickness (depth to bedrock) for each hole, made the sqlite database (collar, geology, rock\_codes tables) + some sql queries

03\_gempy\_model - pulled the contacts out of the drillhole logs, converted them to x/y/z (angled holes need trig), built the model in gempy, added topography from the collar elevations

model units (top to bottom)

Cainozoic - sand, alluvium, duricrust

Permian - Paterson Formation

Rudall Complex

Throssell Range Group



the Rudall is older but sits on top of the Throssell in 22 holes so theres a thrust. it dips about 13 degrees to the SW. the cover on top is basically flat and pretty thin (the permian is only \~6 m thick on average and missing in a lot of holes)



pics

cross section	geological map

images/section\_ew.png	images/geological\_map.png



the interactive 3d models are in outputs/ (pyvista one and plotly one). github doesnt show html files so download them and open in a browser



running it

pip install pandas numpy matplotlib scipy scikit-image gempy gempy\_viewer "pyvista\[jupyter]" trame-pyvista plotly jupyterlab



then run the notebooks in order (01 -> 02 -> 03). paths are relative to the notebooks folder



todo

\[ ] notebook 4 (export stuff for power bi)

\[ ] power bi dashboard (cover thickness map, drilling stats)

\[ ] requirements.txt

\[ ] maybe add the miles ridge holes next door to make the model bigger

