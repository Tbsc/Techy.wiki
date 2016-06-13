# Welcome to the Techy wiki!

    // Try to guess what this code does... (hint: nothing)
    Page pageToOpen = null;
    for (Page page : getPages()) {
        if (page.getLocation() == Location.RIGHT_SIDEBAR) {
            pageToOpen = page;
        }
    }
    WebBrowser.show(page);

This wiki will contain information about (mostly) everything Techy has to offer. Lets get right into it, shall we?