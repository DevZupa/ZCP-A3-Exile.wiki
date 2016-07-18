##Battleye filters

###Normaly these are not needed but I place these here just to be sure

* on the line of 'isPlayer' add

```sqf
!="if (isPlayer _this) then {}"
```

* on the line of 'units' add


```sqf
!="if (count units group _this>1) then"
```