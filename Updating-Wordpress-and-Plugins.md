This is a guide for updating the Wordpress core and "official" plugins.

# Wordpress

# Tree View

Added a call to a revisionary function called `page_has_pending_revision()` to `cms-tree-page-view/function.php` line ~1488 to flag pending revisions.

# Revisionary

There are several changes to revisionary. Consult "diff". (more to come)

# WPML

Replace the original WMPL flags with our own in `wp-content/plugins/sitepress-multilingual-cms/res/flags`