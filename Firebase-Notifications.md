# Administration

The network settings can be used to force all blogs to use one Authentication Key. It is also possible to allow all blogs to optionally use the global Authentication Key.

If the network admin allows blog admins to edit settings, they can be independently set for each blog.

# Topics

To send notifications, each blog generates a news topic combined with it's blog ID and a language code.

Each blog by default has a `/topics/[BLOG_ID]-[LANG_CODE]-news`. Other topics can be added by Admins in the Page _Push Notifications_ -> _Settings_. The convention is `/topics/[BLOG_ID]-[LANG_CODE]-[TOPIC]`.

# Sending Notifications

Notifications have to be entered for each language. Automatic translation from the blog's main language to other languages is supported. If the entry for a language is empty, no notification will be send for this specific language.