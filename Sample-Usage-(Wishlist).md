### Not Implemented
```
hue on --groups lamp
hue on --groups lamp --lights 1
hue on --lights 1,2,3,4,5 -r 200 -g 200 -b 200
hue on --lights 1,2,3,4,5 --rgb 200,200,200
hue on --lights 1,2,3,4,5 -h 100 -v 100
hue set --rgb 200,200,200 --groups ceiling
hue set --color red --groups ceiling,lamp
hue set --brightness 200 --lights 1,2,3
hue set --brightness max --lights all
hue set --brightness 50% --groups lamp
hue set --scene Reading
hue fade --rgb 200,200,200 --duration 25
hue fade -hv 100,100 --duration 100
hue group --lights 1,2,3 --name ceiling
hue ungroup --name ceiling
hue schedule --scene Concentrate --time 7:15 --days MTWRF
hue schedule --scene Concentrate --time 7:15 --days mtwrf
hue schedule --rgb 200,200,200 --time 21:15 --days all
hue schedule --scene Relax --time 8pm --days Monday,Tuesday
```

set && fade are basically the same thing, only fade requires a duration argument

on is basically the same thing but requires no arguments besides lights or groups