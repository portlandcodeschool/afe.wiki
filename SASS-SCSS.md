
# Self-paced learning resources
It is really important to use flipped classroom techniques and provide students with a self-paced method to learn basic concepts outside of class and practice those concepts in class.

##Screencasts
Every student has a Treehouse account. Treehouse has an introductory sequence of Sass classes. If they are good enough, we should use them.

We need to watch these and see
1) are they still relevant
2) do they get students to where they need to be for the projects (and for real-world work)?

* http://teamtreehouse.com/library/sass-basics
* http://teamtreehouse.com/library/advanced-sass
* http://teamtreehouse.com/library/modular-css-with-sass

I don't know if we need to go all the way into Compass. Do we? There are lots of cool things in there.
http://teamtreehouse.com/library/compass-basics


There's another set of videos I've seen on SitePoint Premium, previewed here:
https://www.youtube.com/watch?v=nbcfeVl4gyI

and sold here:

* http://css-snippets.com/sass-courses/step-by-step-sass/
* http://css-snippets.com/sass-courses/the-next-step-sass-compass/

For an additional $45 over Treehouse, I'm not sure of the additional value.

## Textbooks

There's a short, cheap one here: http://abookapart.com/products/sass-for-web-designers

I have a copy you can look at if you like. There are others I can add to this list, but this one is scaled to the depth of the class. Should we recommend it?

## Interactive tutorials

Are there any?

#Week-by-week

##Intro to Sass
* How preprocessors work
* Variables & nesting
* Parent & selectors
* commenting and output styles
* Review your output--ie, common pitfalls of beginners

##Sass & Gulp/Grunt + next level
* Let's get Sass running with Autoprefixer, watching and error reporting
* File Directory setup, partials and manifest files
* Mixins and Functions - mixins will be more important for most students
* By using mixins, we can use libraries like Bourbon, Compass or roll our own (create your own useful library)

##Debugging Sass
* Source maps
* Editing Sass directly from Chrome (?)

##Sass and responsive development
* Extends and placeholders
* Extends + media queries
* how we can use functions and extends to create a grid system
* how we can use variables to keep media queries consistent
* nest media queries inside selectors for easier viewing, rather then all at the end (blah)
* more...

##Sass and styleguides
* ultimate ability to make consistency
* can easily create themeable websites, so colors and fonts can be swapped out in an instant
* best example is in working with something like Bootstrap, which is essentially a complicated styleguide. let's run through an example of processing Bootstrap (or some other front end framework).


#Notes

Incorporate into presentation/topic page

## Introductory/conceptual
* SCSS syntax is a superset of CSS - everything you know still works, you just get to add new & cool techniques
* Sass is more efficient (it does more with less code) and expressive (it is better at describing what is going on)

## Project organization
* The Sass `@import` directive and the use of underscore names allows well-structured file organization. Names with leading underscores are not converted to CSS by themselves, they are imported into the primary SASS file. (http://thesassway.com/beginner/how-to-structure-a-sass-project). This is, like many of the techniques taught in this class, overkill for small projects but a matter of survival in larger projects.

## Responsive Design
* Use variables to keep track of breakpoints (http://bradfrost.com/blog/post/7-habits-of-highly-effective-media-queries/)
$bp-small : 24em; $bp-med : 46.8em; $bp-large : 50em; $bp-xl : 73em;
