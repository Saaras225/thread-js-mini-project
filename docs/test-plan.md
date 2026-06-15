# <font color="2798F5">Test Plan - ThreadJS</font>
<details>
  <summary>Expand to see Test Plan</summary>

## Objective
Verify that the new features planned for future release of Thread v1 work correctly and provide a good user experience.

## Scope
On a global level, features included the following topics, which will be later explained in depth :
- Posts
- Comments
- Likes/Dislikes
- Filters
- User Profile
- User Status (Bio)
- Email Notifications
- Password Reset

## Test Types
In order to ensure the quality of the product,it’s important to execute diverse types of texts in all the different stages of the project.

- Exploratory Testing
- Functional Testing
- UI Testing
- Regression Testing

## Risks
The project is currently in an early development stage, which may introduce uncertainties and changes throughout the testing process.

- Project is still in development (v0).
- Requirements may change before release.
- No direct communication with developers or customer.

## Exit Criteria
Testing activities will be considered complete once the agreed quality standards have been achieved and the product is stable enough for the next stage of development or release. 

- Critical functionality works as expected.
- No blocking or critical defects remain open.
- Test execution has been completed for planned test scenarios.
- Major defects have been documented and communicated.

</details>
___

# <font color="2798F5">Test Ideas</font>

<details>
  <summary>Expand to see Test Ideas</summary>

## Posts
Verifies that users can like or dislike a post, also that the like system updates correctly when users like/dislike, update or delete a post.

### \-Like Post
- User can like a post.
- Like count increases (1 like, 1 count).
- User cannot like the same post multiple times.
- Switching from dislike to like works correctly.

### \- Dislike Post
- User can dislike a post.
- Dislike count increases.
- User cannot dislike the same post multiple times.
- Switching from like to dislike works correctly.

### \- Update Post
- User can edit their own post.
- Empty content is not allowed.
- User cannot edit another user’s post.

### \-  Delete Post (Soft Delete)
- User can delete their own post.
- Post is hidden from users.
- Post remains stored in the database.


## Comments
Ensure that user can update or delete their own and also that user can like/dislike other users comments, verify input validation rules are properly enforced during updates. 

### \- Update Comment
 - User can edit their own comment.
 - Validation works correctly.
### \- Delete Comment (Soft Delete)
 - User can delete their own comment.
 - Comment is hidden from users (Soft delete)
 - Comment remains stored in the database.
### \- Like/Dislike Comment
 - User can react to comments.
 - Counts update correctly.
 - Switching reactions works correctly.

## Filters
Verify that only posts with the selected filters are displayed.

### \- Hide My Posts
 - Only posts from other users are displayed.
### \- Show Liked Posts
 - Only posts liked by the user are displayed.

## Reactions Information
Checks that the correct list of users who reacted is displayed and that empty states are handled properly. 

### \- Display Who Liked/Disliked post
 - Correct users are displayed.
 - Empty lists are handled correctly.

## User Profile
Validates that users can update their profile information, email format and other required fields are properly updated. 

  ### \- Update Profile
 - User can update profile information.
 - Email format validation works.
 - Required fields are validated.
  ### \- User Status (Bio)
 - User can add and edit a bio.
 - Character limits are enforced.
 - Bio is displayed below the username.

## Email Features
Validates the system’s email-related functionalities, including password recovery, notifications, and content sharing. It ensures that emails are correctly sent, received, and handled, and that edge cases such as invalid addresses or expired links are properly managed. 

 ### \- Forgot Password
 - User receives reset email.
 - Reset link works correctly.
 - Expired tokens are rejected.
 ### \- Email Notification for Likes
 - User receives notification when their post is liked.
 ### \- Share Post by Email
 - User can send a post by email.
 - Invalid email addresses are rejected.

</details>
___

# <font color="2798F5">Improvements/Suggestions</font>
<details>
  <summary>Expand to see Improvements/suggestions</summary>

In order to expand the scope of some functionalities, it is suggested that some other test could be executed to ensure that content is accurate, useful, and properly updated, and that edge cases are handled correctly. 

## Like/Dislike - Posts
Recommended behavior:
 - Like and dislike should be mutually exclusive.
 - Clicking the same reaction again removes it.
 - Reaction counts should update immediately.
 - Users should be able to see who reacted.
 - Post authors should receive notifications when someone likes their post.
 - User should be able to share a post
 - User should be able to repost another user’s post

## Forgot Password
Recommended behavior:
 - Do not reveal whether an email exists in the system.
 - Use unique and secure reset tokens.
 - Tokens should expire after a limited time (15–60 minutes).
 - Tokens should be single-use.
 - Use HTTPS for all password reset links.
 - Send a confirmation email after a successful password change.
 - Enforce strong password requirements.

</details>
