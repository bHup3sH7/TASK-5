Laundry Services Website
A simple laundry service webpage made with HTML and CSS.

Pages

Navbar with a logo, nav links, and a username button
Hero section with a heading, description, button, and an image

What I Used

float to place things side by side
clear to reset floats
display to control block and inline elements
position to fix the username button in the navbar
overflow to keep things inside their containers

How to Open
Download both files in the same folder and open index.html in your browser.

Files

index.html
style.css
README.md

Difficulties I Faced

1. Username not staying in the navbar
   The username button was floating outside the navbar and appearing below it. I fixed it by using position absolute and top to pin it inside the navbar properly.
2. Nav links not centering
   Without flexbox, getting the nav links to sit in the middle between the logo and username was hard. I had to float the logo left, position the username with absolute, and use overflow hidden on the links to make them fill the space in between.
3. Hero image getting cut off
   The right side image kept getting cut off at the bottom. The problem was using width 100% and height auto which made the image too tall for the container. I fixed it by giving the image a fixed width and height in px.
4. Image sitting too low
   After fixing the size, the image was still too low and getting clipped. Too much margin-top was pushing it down. I removed the margin-top and used padding-top on the container instead to control the spacing better.
5. Not using flexbox
   The whole layout had to be done without flex. Everything had to be done using float, clear, display, position and overflow which was tricky because float does not behave the same way as flex and needs a clear div to reset properly.
6. Logo image not showing
   The first logo image URL was broken. I had to find a working image URL and also add proper width and height in CSS to make it display correctly inside the navbar.
