### Implemented
```
lights config --username username --ip bridge_ip
lights register
lights list
lights on|off --lights <all|1,2,3>
```

### Not Implemented
```
lights on --lights all
lights off --lights all
lights on --groups lamp
lights on --groups lamp --lights 1
lights on --lights 1,2,3,4,5 -r 200 -g 200 -b 200
lights on --lights 1,2,3,4,5 --rgb 200,200,200
lights on --lights 1,2,3,4,5 -h 100 -v 100
lights set --rgb 200,200,200 --groups ceiling
lights set --color red --groups ceiling,lamp
lights set --brightness 200 --lights 1,2,3
lights set --brightness max --lights all
lights set --brightness 50% --groups lamp
lights set --scene Reading
lights fade --rgb 200,200,200 --duration 25
lights fade -hv 100,100 --duration 100
lights group --lights 1,2,3 --name ceiling
lights ungroup --name ceiling
lights schedule --scene Concentrate --time 7:15 --days MTWRF
lights schedule --scene Concentrate --time 7:15 --days mtwrf
lights schedule --rgb 200,200,200 --time 21:15 --days all
lights schedule --scene Relax --time 8pm --days Monday,Tuesday
```