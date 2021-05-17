The change from the outdated `QWebKit` based browser engine to the Chrome based `QWebEngine` is mainly an "under-the-hood" change. But it has also impact to the end user, as it affects features like the embedding of web content on the board.

# Web browsing

With the switch to `QWebEngine` OpenBoard comes with an up-to-date and fully HTML5 compliant browser engine, which is able to render modern web sites correctly. It can even run web conference applications like Jitsi or BigBlueButton from within OpenBoard including access to camera and microphone.

The context menu allows to navigate in history, to open links in new tabs or to view the source code of a page or open a web inspector window for debugging.

The browser has is however still a very simple user interface and lacks much of the functions you might be used from external browsers like bookmark management, auto-completion, etc.

# Embedding web content

One of the main reasons to have a built-in web browser within OpenBoard is the ability to take web content and to embed it on OpenBoard pages. This feature has undergone several changes in the past, and as Adobe Flash as the main technology for embeddable content was replaced by HTML5 features, JavaScript and other technologies, it was getting less useful recently.

The switch to the new web engine offers the possibility to rework the embedding of web content. We will not offer the following options:

* Embed a complete web page as widget on an OpenBoard page. This feature did exist before and is unchanged.
* Embed a screenshot of a complete web page or a selected part of the page. This feature did exist before and is unchanged.
* Embed a video or audio player from a web page offering oEmbed information (e.g. Youtube, Vimeo and many others).
* Embed an `<iframe>` from a web page as widget. 
* Embed an image from a web page.

# Changes with widgets

# Compatibility with previous boards

# Browser engine updates