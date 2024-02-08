## Intro
<p>The UserAccountSettings page is where the user will go to make changes to their account, whether that be toggling dark mode for the website or resetting their password. The page itself has a button to return to the previous page (in this case, settings is accessed from their UserProfile).</p>

## Imports
<img width="569" alt="UserAccountSettings Imports" src="https://github.com/GrantGremillion/Capstone-Project/assets/95502340/adabff46-8978-4aa3-82a2-d440e65a9a6f">

* The HeaderBox and Navbar are objects we premade to make page creation more streamlined.
* This page utilizes FormGroup and FormControlLabel to handle switch creation (for dark mode).

## Page Layout
### Main Function:
<img width="193" alt="UserAccountSettings Func" src="https://github.com/GrantGremillion/Capstone-Project/assets/95502340/c9bb3ab2-8752-4224-bf98-7d9f906c7eef">

### Function Components
<img width="412" alt="UserAccountSettings Internals 1" src="https://github.com/GrantGremillion/Capstone-Project/assets/95502340/648fa025-a372-4255-88c8-59d1da04cd17">

* The constants navigate, handleClick, and goToProfile handle when the user clicks a button on the page.
* The first Box shown displays the solid background color to the user and makes sure it covers the whole background at all times.

<img width="670" alt="UserAccountSettings Internals 2" src="https://github.com/GrantGremillion/Capstone-Project/assets/95502340/aa32eea2-cf78-46e9-ac8f-8661a2f13990">

* NavBar at the top creates the colored segment at the top of the page and displays the Sites name at the top left.
* Container and Grid are used to hold and position the rest of the objects on the page.
* The subsequent grids are used to hold and place the individual buttons and switches on the page.

## Resulting Page
<img width="958" alt="UserAccountSettings Full Page" src="https://github.com/GrantGremillion/Capstone-Project/assets/95502340/b38ba182-c86e-42b2-accf-c55036f67268">
