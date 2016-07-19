Under construction

##Config file

Following configs can be found @ [fn_config.sqf](../blob/master/server_addon_code/a3_zcp_exile/fn_config.sqf)

1.
> ```sqf
> ZCP_dev = false;
> ```
> **Description:** Override allot of data on the go for development testing.  
> **Values:** false | true

2.
> ```sqf
> ZCP_AI_Type = 'DMS';
> ```
> **Description:** Define if you want AI and what system you use for it.  
> **Values:** 'DMS' | 'FUMS' | 'NONE'

3.
> ```sqf
> ZCP_useOldMessages = false;  
> ```
> **Description:** Use the exile toasts (false) or the old notifications (true).  
> **Values:** false | true

4.
> ```sqf
> ZCP_DMS_ExileToasts_Title_Size			= 22; // Size for Client Exile Toasts  mission titles.
ZCP_DMS_ExileToasts_Title_Font			= "puristaMedium"; // Font for Client Exile Toasts  mission titles.
ZCP_DMS_ExileToasts_Message_Color		= "#FFFFFF"; // Exile Toasts color for "ExileToast" client notification type.
ZCP_DMS_ExileToasts_Message_Size		= 19; // Exile Toasts size for "ExileToast" client notification type.
ZCP_DMS_ExileToasts_Message_Font		= "PuristaLight"; // Exile Toasts font for "ExileToast" client notification type.
> ```
> **Description:** Configurations for displaying exile toast messags. Only edit this if you know what you are doing.   