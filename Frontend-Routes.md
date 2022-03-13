# Frontend Routes
These are the front-end routes that users access to view pages on the browser

### Landing page/home page
   * /
      * This page changes depending on if a user is logged in or not logged in.

### Explore page
   * /explore
      * All users can access the explore page to browse all images in the database.

### Image detail page
   * /images/:id
      * All users can access an image's detail page, which shows the full-sized image, the image's poster's username, the date the image was posted, the caption associated with the image, and all comments associated with the image.
      * The image's poster can edit the image and the caption, as well as delete the image.
      * Logged in users can post comments on the image, as well as delete their own comments.

### Post an image modal
   * /images/new
      * Logged in users can access the post image modal through the navigation bar to post an image.

### Edit image modal
   * /images/:id/edit
      * The image's poster can access the edit image modal through the image's detail page.
      * The image's poster can delete the image through the edit image modal