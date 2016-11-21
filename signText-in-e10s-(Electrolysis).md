use https://github.com/sharapanoff/signTextJS/tree/master

download the source and load the addon by **about:debugging** -> **Load Temporary Add-on**

### Changes:
* split the code into content-script and addon-script
* the content-script injects page-script via SCRIPT element

###Workflow:
* page calls its **signText**
* the page-script 
 * sends a message to the content-script - **signText_msg_PageCallsSignText**
 * blocks its thread by ALERT
* the content-script sends a message to the addon-script - **signText_msg_ContentCallsSignText**
* the addon-script 
 * calls its **signText** 
 * sends a result message to the content-script- **signText_msg_AddonReturnsSignTextResult**
* the content-script sends a result message to the page-script- **signText_msg_ContentReturnsSignTextResult**
* the page-script receives the result and stores it into a global variable
* user unblocks the main thread (by closing the alert)
*  **signText** returns the result (from the global variable)

