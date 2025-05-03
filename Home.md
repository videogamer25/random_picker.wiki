Welcome to the random_picker wiki!

The gist of this project is that we have a standalone java program that generates an html page (serverless) that runs an "animation" (JS routine swapping a CSS border indicating selection between available items) and lands on one of a handful of options (consisting of a small image and a bit of text). Once it lands on a selection it'll perform an action tied to the selection - such as playing a video clip, navigating to a particular URL, etc. 

The standalone program will let the user dial in a slew of options - how many items, image/text/action for each, how long between clicking the button for it to pick an option and when it is selected, etc. We'll definitely want the ability to save/load profiles so they can be edited quickly too.

One example use case is you could have a handful of video clips to play at one point on a livestream and then generate a page with this tool that'll pic one for you and play it when you're ready.