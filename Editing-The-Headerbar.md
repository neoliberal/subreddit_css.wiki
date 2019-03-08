There are 4 parts to the headerbar: The image, the title text, the hover text, and the link itself.

## Changing The Image

The easiest way to change the image is to delete the previous image, and upload a new one, rather than changing the image link in the CSS. Images are scaled such that there should be no white space regardless of screen resolution. However, you'll want to use an image approximately 790px by 112px to avoid having regions of the image cropped on a standard 1920x1080 monitor. From a style perspective, avoid images that are very noisy, or have lots of bright colors. With the already-busy design of the subreddit, it's easy to make the page [visually overwhelming](https://www.lingscars.com/).

The steps are:
* go to the [/r/Neoliberal stylesheet](https://www.reddit.com/r/neoliberal/about/stylesheet). 
* Figure out which image you want to replace. It will be named in the form "headerbar-img-[1,2,3]".
* Save a copy of the existing image, so you can revert if necessary (standard CSS reverts do not affect images).
* Delete the image you wish to replace.
* Upload a new image using the box at the top center of the screen. Be sure to give it the correct title ("headerbar-img-[1,2,3]"), and select whether it is a jpg or png.
* Despite the fact that you haven't touched the CSS, you'll need to click on the "Save" button under the CSS for changes to be applied.
* If you get an error, you likely misspelled the image title.

## Changing The Title Text

The title text is currently stored in the CSS `content` property, but this may change in the future. Look for the CSS tags in the form:

    .side .md a[href="#headerbutton-2"] + a:after {
      content: "Roots Of The Kashmir Conflict"; 
    }

To change the text, simply replace the text within the quotes. Be sure to not accidentally delete the quotation marks, semicolon, colon, or curly braces, as this will break the CSS.

## Changing The Hover Text

Like the title text, this is found within the CSS. Look for tags in the form:

    .side .md a[href="#headerbutton-2"] + a:hover::after {
      content: "/u/Cuddlyaxe details how the British withdrawal from the Indian subcontinent set the stage for conflicts that continue to this day.";
      box-shadow: 219px 0px 0px 220px rgba(0, 0, 0, 0.7); 
    }

Simply change the text within the "content:" section, and don't delete the formatting characters.

## Changing The Link

The link can be found within the [subreddit settings](https://www.reddit.com/r/neoliberal/about/edit/) within the sidebar section at the very top. The way the CSS works is by taking the first strong line (ie. bold) (ie. proceeded by a "#"), and styling the content within that line.

As of the time this is written, the line currently looks like this:

    #[](#headerbutton)[](https://twitter.com/ne0liberal)[](#headerbutton-2)[](https://www.reddit.com/r/neoliberal/comments/awiz4h/a_rundown_of_the_ideological_roots_of_the_kashmir/)[](#headerbutton-3)[](https://www.reddit.com/r/neoliberal/comments/awxdxx/charter_cities_ama/)

While that is a lot of text, it breaks down nicely. Each button has two parts: the button itself `[](#headerbutton)`, and the link `[](https://example.com)`. You probably don't want to touch anything but the links, so just find the URL you want and replace that.

Keep in mind, there is no way to undo the changes you make to the sidebar, and the formatting here is even more finicky than the CSS. Do not put spaces between any elements. Do not accidentally remove a square bracket or paren. And do not remove the initial octo-hash-pound-thorpe-tag-sign "#".