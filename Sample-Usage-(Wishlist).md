### Not Implemented
```
hue on --groups lamp
hue on --groups lamp --lights 1
hue on --lights 1,2,3,4,5 -r 200 -g 200 -b 200
hue on --lights 1,2,3,4,5 --rgb 200,200,200
hue set --rgb 200,200,200 --groups ceiling
hue set --color red --groups ceiling,lamp
hue set --brightness 50% --groups lamp
hue set --scene Reading
hue group --lights 1,2,3 --name ceiling
hue ungroup --name ceiling
hue schedule --scene Concentrate --time 7:15 --days MTWRF
hue schedule --scene Concentrate --time 7:15 --days mtwrf
hue schedule --rgb 200,200,200 --time 21:15 --days all
hue schedule --scene Relax --time 8pm --days Monday,Tuesday
```