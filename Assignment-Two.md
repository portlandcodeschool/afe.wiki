this assignment has students style some cards according to the Google Material Design language.

Rough steps: 

0. Fork this repo and clone it to your machine: https://github.com/portlandcodeschool/afe-cards  We may need to do this as a code-along in class as a review for students and to make sure everybody gets it ok. 

0. Verify that you can build the SCSS files using your tool chain's Sass preprocessor. You don't need autoprefixer yet because we only require that the site work on Chrome for now.

0. Review the [Material Design section on cards](https://www.google.com/design/spec/components/cards.html#cards-usage)

0. Design a "card" SCSS component that has the following characteristics:

* It must contain an image. You can use a placeholder image from https://placehold.it/, a colored banner with the topic word (HTML, CSS, etc.), or an image that evokes the topic of the card.
* It must have a title.
* It must have a summary that is always visible.
* It must have one action that reveals the description.
* It must have a description that only appears when requested. Note Material Design does not allow flipping, so review the specification to see what sort of animation is legal within the language.
* It must have a second action that links to an authoritative site (like MDN or sass-lang) that you can depend on later.

0. Create at least three cards with real content in each topic area.
