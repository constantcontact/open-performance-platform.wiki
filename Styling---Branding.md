Branding and styling is pretty simple.  

## Adding your logo:

Modify the `css/custom.css` file.  In that file is a template for changing the header and logo.

    /**** change your logo ****/
    /* set header background color and height */
    #header { background-color: rgba(43,94,140,.85); height:60px;}
    /* set logo image and adjust padding to fit the width.  You can also change the text color of Open Performance Platform */
    #header .title { background:transparent url(/images/speedometer.png) no-repeat; padding-left:95px; color:#fff  }

## Theming

To change the overall color scheme, EXTJS uses SASS.  You can also change to any of their other themes available.  For information on EXTJS theming or changes themes, see their docs.

[http://docs.sencha.com/extjs/5.1.1/guides/core_concepts/theming.html](http://docs.sencha.com/extjs/5.1.1/guides/core_concepts/theming.html)