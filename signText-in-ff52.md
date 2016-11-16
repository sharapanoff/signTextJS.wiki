use https://github.com/sharapanoff/signTextJS/tree/signTextJsPlus_addon_v52

download the source and load the addon by [about:debugging](about:debugging), **Load Temporary Add-on**

it splits the code into content-script and addon-script
the content-script injects page-script via SCRIPT element

* the page-script sends a message to content-script - **signText-message-rq**
* the content-script send a message to addon-script - **Call_Addon_signTextRq**
...[TBD]
