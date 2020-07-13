The software reads measurement files from the directory `/incoming_data/`. The files should be csv-format with first row as the header. Example:

```
time,type,"[00,00]","[01,00]","[00,01]","[01,01]"
2020-07-06 18:00:00,Resistivity,1633.110000,1673.360000,1116.250000,1123.810000
```

**Time** is formatted in decreasing order of magnitude: `%Y-%M-%D %H:%M:%S`

**Type** in the software's current form is redundant but is meant to be able to expand upon. `Resistivity` is the only valid value for type.

**Coordinates**. Width and height are set upon project start and defines the size of the heatmap and contour plots. The column names for the coordinates are formatted as follow: `"[{:2d},{:2d}]".format(x, y)`. Coordinate [00,00] marks upper leftmost cell. 

