# Backend Routes

## HTML
* GET / StaticPagesController#root - Initial Page Rendered Onmount

## API Endpoints

### **users**
* POST /api/users - Sign Up

### **session**
* POST /api/session - Log In
* DELETE /api/session - Log Out

### **videos**
* GET /api/browse - Home Page with all videos
* GET /api/browse/watch/:id - Video Player

### **genres**
* GET /api/genres/ - All Genres and all associated video_ids for each genre

### **my_lists**
* GET /api/mylist/:user_id- Personal List of videos
* POST /api/mylist/:user_id/- Adds video to mylist (Using current_user)
* DELETE /api/mylist/user_id/ - Deletes video off mylist (Using current_user)

### **search**
* GET /api/search/ - Searches for videos based on a filter