# API-Routes
These are the express routes that this website uses to communicate with the database

## Images
* All users can access the explore page to browse images
   * GET /api/images
* All users can see an image and all of the images' details, including all comments associated with the image
   * GET /api/images/:id
* Logged in users can post an image
   * POST /api/images/new
* Logged in users can edit their own images
   * PUT /api/images/:id/edit
* Logged in users can delete their own images
   * DELETE /api/images/:id

## Comments
* Logged in users can post a comment on an image
   * POST /api/comment/new
* Logged in users can delete their own comments on an image
   * DELETE /api/comment/:id