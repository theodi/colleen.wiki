Site should go full screen.

Small rollover navigation in top let corner: i / Full Screen / Sound icons

When rollover i a drop down icon list appears that matches menu. Click to launch overlay in centre of window. (what happens on a small screen?)

This is as close as you can get to full screen in JavaScript:

    <script type="text/javascript">
    window.onload = maxWindow;

    function maxWindow() {
        window.moveTo(0, 0);


        if (document.all) {
            top.window.resizeTo(screen.availWidth, screen.availHeight);
        }

        else if (document.layers || document.getElementById) {
            if (top.window.outerHeight < screen.availHeight || top.window.outerWidth < screen.availWidth) {
                top.window.outerHeight = screen.availHeight;
                top.window.outerWidth = screen.availWidth;
            }
        }
    }

    </script> 


Info appears as an overlay on the main animation. Each section is a separate HTML page so we can track which areas are looked at.

Menu:
* About (default) - fa_info_circle - about text, newsletter sign-up form, 3 x sponsor logos (small)
* Artist - fa-lightbulb - JF biog and statement about the work
* Data - fa-bar-chart - text on the data we've used, click to access chart.html in new window, info about SOCIAM
* License - fa_copyright - text about licence and how work like this can be open-sourced
* News - fa-newspaper - updates and links to newsletters (in future)
* Credits - fa_group - team and sponsors (with images and links)
* Contact - fa_comments - newsletter sign-up and ODI and Propela contact details for speaking enquiries

Add G-Analytics (the code is in current website as provided by The Space)

Also add a way to share via: twitter / fb / email
