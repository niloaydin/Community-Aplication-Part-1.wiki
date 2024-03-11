# Overview of the Community Platform
In this page, we discuss the functional requirements regarding creating a Community Platform. The goal of this platform is to provide a space to people who want to create a community and find people with similar interests and connect with them.

## Functional Requirements

* **F1**: The system shall authenticate users with email and password.
* **F2**: The system shall allow users to add avatar, bio, and name.
* **F3**: The system shall allow users to see their profile page.
* **F4**: The system shall allow users to edit their profile info.
* **F5**: The system shall have roles for users such as Creator (Owner), Moderator, and User.
* **F6**: They system shall allow users to create a community, and one they created the community, the system change their role to a Owner in that specific community.
* **F7**: The system shall assign the **creator** of the community as an **owner**.
* **F8**: While creating the community, the system shall provide media type for data fields regarding posts such as image, geolocation, text, date etc.
* **F9**: The system shall allow only Creator to assign title, description, and rules for the community page.
* **F10**: The system shall allow only Creator to assign or discharge **moderators**.
* **F11**: The system shall allow users to post contents.
* **F12**: The system shall allow users to comments on posts.
* **F13**: The system shall allow users to edit their posts.
* **F14**: The system shall allow users to edit their comments.
* **F15**: The system shall allow users to delete their posts.
* **F16**: The system shall allow users to delete their comments.
* **F17**: The system shall allow users to **upvote** or **downvote** posts or comments.
* **F18**: The system shall allow users to report other users or posts to moderators.
* **F19**: The system shall allow moderators to kick users from the community.
* **F20**: The system shall not allow the same user who was kicked out from the community join again into the same community.
* **F21**: If the community is public, the system shall allow users to join community without acceptance from moderators or owner.
* **F23**: If the community is private, the system shall let users to join community via invitation.
* **F24**: If the community is private, the system shall have a mechanism for users to generate invitation secret through which new user will provide while sending a request to attend a private community.
* **F25**: The system shall allow communities have multiple **moderators** while allowing only one **owner**.
* **F26**: The system shall not allow moderators to kick another moderator, only the owner can kick moderators.
* **F27**: The system shall allow owner to give up their role without transferring to another person as an owner.
* **F28**:The system shall not allow users to edit another user's post or comments.
* **F29**: The system shall allow moderators and owners to delete users' posts or comments.
* **F30**: The system allow users to cut loose from the community.
* **F31**: The system shall allow users to delete their accounts.
* **F32**: The system shall provide sorting mechanism for posts in a community. 
* **F33**: The system shall not let Creator to delete the community, but instead shall let Creator to archive the community.
* **F34**: The system shall not put a character-limit for a post.
* **F35**: The system shall let owners to create different schemas for different kind of posts.

## User Stories
### Creating a Community
Mertkan is interested in Formula 1. He likes watching and following Formula 1 races and news. He wants to find people who follow Formula 1 races like himself on the internet. To do this, he joins a Community Platform and wants to create a community for Formula 1. After clicking on the Create Community button, he sees the fields to be filled for the community to be created. He determines the name of the community, its description, different post structures within the community, and whether the community will be public or private. After filling out the fields, he clicks the Create button and the community is created. Since he created the community himself, he becomes the community owner.

### Sharing Post in Community
Nilay sees the public Formula 1 community and decides to join. She is looking for a friend to watch the Formula 1 race happening the next day. She clicks on the "Find Friend" post structure within the community and creates a post. To create the post, she enters the title, when the race will take place, and where the race will be watched, and then shares the post.


## Basics Use Cases for Creating a Community and Publishing a Post

**Diagram 1: Creating a Community for Tv Shows**


![community](https://github.com/niloaydin/SWE-573-HW/assets/95232568/e6650824-b5b6-4a9a-bf7e-5a3205f244f8)


**Diagram 2: Publishing a Post in a Community**


![share_post](https://github.com/niloaydin/SWE-573-HW/assets/95232568/f826fe87-af96-43c6-959a-0546de37fd7f)




