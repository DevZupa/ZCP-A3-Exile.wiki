##Installation instructions

0  -  [Download](https://github.com/DevZupa/ZCP-A3-Exile/archive/master.zip) the files. If you don't want to customise [go to step 2](2  -  Place the PBO)
 
1  -  Configurate your server in the fn_config.sqf ( If you have a special map (eg Takistan), check the fn_start.sqf aswell for map sizing) and REPACK the PBO.  

2  -  Place the PBO file (a3_zcp_exile.pbo) it in the @ExileServer/addon folder of your Exile server.  

3  -  Add zcp.sqf to your mission folder.  

4  -  Call zcp.sqf from initPlayerLocal.sqf  
```sqf
execVM "zcp.sqf";
```
*Note: The position doesn't really matter.*  
 
6. Add/edit the following code block to your *config.cpp*


 

6) Add some Battleeye filters defined in next set of instructions
7) Place everything in your server and restart! DONE 
 
```sqf
class CfgNotifications
{
    class Success
    {
        description = "%1";
        title = "Success";
        iconPicture = "\A3\ui_f\data\map\mapcontrol\taskIcon_ca.paa";
        iconText = "";
        color[] = {0.7, 0.93, 0, 1};
        duration = 5;
        priority = 0;
        difficulty[] = {};
    };
    class Whoops
    {
        description = "%1";
        title = "Error";
        iconPicture = "\A3\ui_f\data\map\mapcontrol\taskIcon_ca.paa";
        iconText = "";
        color[] = {0.7, 0.93, 0, 1};
        duration = 5;
        priority = 0;
        difficulty[] = {};
    };
    class ZCP_Init
    {
        description = "%1";
        title = "ZCP Spawned";
        iconPicture = "\A3\ui_f\data\map\mapcontrol\taskIcon_ca.paa";
        iconText = "";
        color[] = {0.7, 0.93, 0, 1};
        duration = 5;
        priority = 0;
        difficulty[] = {};
    };
    class ZCP_Capped
    {
        description = "%1";
        title = "ZCP Capped";
        iconPicture = "\A3\ui_f\data\map\mapcontrol\taskIcon_ca.paa";
        iconText = "";
        color[] = {0.7, 0.93, 0, 1};
        duration = 5;
        priority = 0;
        difficulty[] = {};
    };
    class ZCP_Capping
    {
        description = "%1";
        title = "ZCP alert";
        iconPicture = "\A3\ui_f\data\map\mapcontrol\taskIcon_ca.paa";
        iconText = "";
        color[] = {0.7, 0.93, 0, 1};
        duration = 5;
        priority = 0;
        difficulty[] = {};
    };
};
```

IF YOU USE FUMS AI

So the config should be for FUMS:

ZCP_AI_Type = 'FUMS'; // NONE | DMS | FUMS
Then, in the github there is the following file:

https://github.com/DevZupa/ZCP-A3-Exile/blob/master/fums_code/fumsinit.sqf

Copy the contents of that file and paste it inside the IF statement of the following file of FuMS
https://github.com/horbin/FuMS-HC-Exile/blob/master/%40FuMS/addons/FuMS/HC/FuMsnInit.sqf

On line 11 for example.