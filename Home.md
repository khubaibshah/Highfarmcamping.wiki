# Welcome to the High Farm Campsite Booking wiki!
Here you can view documentation on the Camping Booking System

## Coding Conventions & Design Standards
This section describes the programming conventions and design standards that the team has agreed on.
### Code Conventions
* **Variable Names:** Camel Case (E.g. thisIsWrittenInCamelCase)
* **Variable Declaration:** Usage of `let` and `const` where applicable, opposed to `var`.
* **Function/Method Names:** Camel Case
* **Database Entity Names:** Lower Case, Underscore Delimited (E.g. just_like_this)
* **Database SQL Attribute:** Lower Case, Underscore Delimited 
* **Single Inline Code Comments:** Single inline comments should be used where appropiate for clarity
* **Block Inline Code Comments:** Function declarations should be preceeded by block comments describing what the function does and the meaning of any arguments/parameters. Particularly complex functionality should be documented here, in the wiki, in further detail.
* **Separation of Concerns:** JavaScript and CSS code is stored in separate, logically named and separated files that are linked to the HTML and loaded after the DOM.

### Design Standards
* **User Interface Theme Colour:**
    * **Hex:** #2F8FD5
    * **RGB(A):** RGB(47, 129, 213, ALPHA[0-1])
    * **CMYK:** CMYK(78, 39, 0, 16)
* **Font Family:** Poppins (Accessible [Here](https://fonts.google.com/specimen/Poppins))
* **Web Icon Set:** FontAwesome v5.0.6 (Accessible [Here](https://fontawesome.com/)) & Glyphicon from Bootstrap v3.3.7
* **Web Icon Formatting:** All Font-Awesome Icons contain the '**fa-fw**' class to ensure a consistent width.
* **CSS Library:** Boostrap v3.3.7 (Accessible [Here](http://blog.getbootstrap.com/2016/07/25/bootstrap-3-3-7-released/))

## Page Structure
* Dashboard
* Book Pitch
* Booking Management
    * Booking Overview
    * Booking History
* Customer Management
* Pitch Management
* Gas Cylinder Overview
* Help
## References
* Muuri (Pitch Management Grid System): https://github.com/haltu/muuri
* Hammer (Used by Muuri): https://github.com/hammerjs/hammer.js/tree/master/
* bCrypt (Password Encryption): https://github.com/shaneGirish/bcrypt-nodejs
* DateRangePicker (Booking): https://github.com/dangrossman/bootstrap-daterangepicker
* Passport (User Authentication): https://github.com/jaredhanson/passport
* Particles (Landing Page Animation): https://github.com/VincentGarreau/particles.js
* Moment (Date Parser): https://github.com/moment/moment
* Bootstrap v3.3.7 (CSS): https://github.com/twbs/bootstrap
* FontAwesome v5 (Icon Set): https://github.com/FortAwesome/Font-Awesome
* jQuery (JS): https://github.com/jquery/jquery
* Mocha (Testing Framework): https://github.com/mochajs/mocha