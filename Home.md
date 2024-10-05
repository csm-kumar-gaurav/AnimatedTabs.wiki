Welcome to the AnimatedTabs wiki!


## Step-by-step guide to develop HTML Skelton for below requirements-
   1. Set Web-page title: "Animated Tab Bar"
   2. Set Menu Tabs:
       * Home
       * Camera
       * Setting
       * Profile
   3. Quick Coding Guide:
       * Step-1: type just !(exclamation point); and expand/click the VSCode IDE IntelliSense hint 
          - which will write down complete < head > element section. 
          - insert index.css file stylesheet reference
          - update web-page header text- "Animated Tab Bar"
       * Step-2: just write div.container and expand/click the VSCode IDE IntelliSense hint
          - a 'container' class created automatically. Similarly, create multiple < div > elements, i.e., menu, menu-item for each item like, home-btn, camera-btn, setting-btn and profile-btn
          - copy codes from https://lordicon.com and embed inside each menu item's < div > section
          - place script references after < /div > section but before < /body > section


## Guide to develop CSS styling for html elements-
   - Write styling code for html body, each of element classes, aliases, etc. 


## Guide to develop JavaScript events for each menu items-
   1. Return following object references
         - create 'menu' object using '.menu-item' CSS class reference (i.e., CSS stylings for .menu-item class selector)
         - create 'firstactive' object using '.item-is-active' CSS class reference (i.e., CSS stylings for .item-is-active class selector)
            * retrieve color from object- firstactive and store into object- activecolor
   2. Sets up a click event listener for each item in the 'menu'
         - When an item is clicked, it retrieves the computed color of the clicked item and uses it to update the border color of the first child of the clicked item.
         - If the clicked item is not already active, it changes the background color of the document body to the item’s color.
         - Finally, it ensures that only the clicked item has the '.item-is-active' class, making it the active item.
* _(Note: This logic helps create an interactive menu where clicking on an item changes its appearance and the background color, providing visual feedback to the user.)_