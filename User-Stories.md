# Images

### **Read**
* As a user, I should be able navigate to a page that displays all of the images I posted and be able to view other user's images page. 

Acceptance Criteria:
- [ ] There should be a navigation link to the "/images" page for each user
- [ ] The images should be easy to see and tell apart from one another
- [ ] Clicking on each image should include a link to that image's single resource page (/images/:id)

### **Create**
* As a logged in user, I should be able to upload an image 

Acceptance Criteria:
- [ ] As a logged in user, I can upload an image with a caption

### **Edit**
* As a logged in user, I should be able to edit my image

Acceptance Criteria:
- [ ] As a logged in user, I can edit my image and caption

### **Delete**
* As a logged in user, I should be able to delete my image

Acceptance Criteria:
- [ ] As a logged in user, I can delete my image
- [ ] Once the image has been deleted, I should see that my image has been deleted from my images page

# Likes

### **Create**
* As a logged in user, I should be able to like an image 

Acceptance Criteria:
- [ ] As a logged in user, I can like an image

### **Delete**
* As a logged in user, I should be able to unlike an image 

Acceptance Criteria:
- [ ] As a logged in user, I want to able to unlike an image

# Comments

### **Create**
* As a logged in user, I want to add a comment for any photo  

Acceptance Criteria:

- [ ] At the bottom of an image's page, there should be a form allowing me to add a comment
- [ ] The form should clearly indicate what information is necessary (text area to fill out)
- [ ] If the form is submitted with invalid data, the form should re-render with error messages
- [ ] If the form is submitted correctly I should be able to see my comment

### **Read**
* As a logged in user, I can view all of the comments I have written

Acceptance Criteria:

- [ ] When I click on an image's page, I should be able view all the comments I have written

### **Delete**
* As a logged in user, I can delete my own comments

Acceptance Criteria:

- [ ] If I am viewing all comments on a post (users/:userId/comments), I should see a "Delete" button next to my comments to delete my comments
- [ ] Once the comment has been deleted, I should see that my comment has been deleted from the post

# Following 

### **Read**
* As a logged in user, I can view all of my followers and all the users I follow

Acceptance Criteria:

- [ ] When I click on a my followers or following, I should be able view a modal of my followers or followings

### **Create**
* As a logged in user, I should be follow an user

Acceptance Criteria:
- [ ] As a logged in user, I can follow an user

### **Delete**
* As a logged in user, I should be able to unfollow an user

Acceptance Criteria:
- [ ] As a logged in user, I can unfollow an user
- [ ] Once the I have unfollowed an user, I should see that they are no longer in my follow list

# Photo feed

### **Read**
* As a logged in user, I can navigate to a page that displays a photo feed including all my follower's recent posts

Acceptance Criteria:

- [ ] There should be a navigation link to the "/" page
- [ ] The images should be easy to see and tell apart from one another
- [ ] Clicking on each user's name in the post should include a link to that user's images page (/images/users/:id)
