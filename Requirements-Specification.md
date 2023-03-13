## Space Page  
1. Any user shall create new space.  
2. When "Create Space" button is clicked, user shall provide name, description and choose public or private space type.  
3. Public spaces shall be accessible via a search.  
4. Public spaces shall be joinable by any user.  
5. Private spaces shall be joinable by moderator invitation only.  
6. When a user clicks to join button, he / she shall become a contributor.  
7. Spaces shall allow users to share posts.  
8. Spaces shall allow user interaction via comments and likes.  
9. A post on a space shall have title, description, link, platform and label.  
10. Spaces shall serve as a common interest / topic sharing platform.  
11. A user creating the space shall have owner authority for that space.
12. Owner shall be able to assign moderator roles to contributors.  
13. Owner shall be able to delete space.
14. Owner shall be able to kick / ban any user from a space.  
15. Owner shall be authorized to perform any operations available for moderators and contributors.
16. Moderator shall be able to invite other users to a private space.  
17. Moderator shall be able to delete other users' post.
18. Moderator shall be able to kick / ban any contributor user from a space. 
19. Moderator shall be authorized to perform any operations available for contributors.  
20. A contributor shall be able to post on a space.
21. A contributor shall be able to view other posts on a space.
22. A contributor shall be able to like / bookmark or comment on other posts on a space.

## Search Requirements
1. When a user searches a keyword without any additional selection, the system shall search for all spaces and posts.
2. The system shall separate search functionality by spaces, posts, or both.
3. When a user searches a keyword, the system shall list related results in a card view.
4. If search keywords include malicious scripts, the system shall prevent them from running on the server.
5. While a search request is pending, the system shall show a loading spinner until the request is resolved or rejected.
6. The system shall display the total count of search results.
7. When a user clicks on a search results card, the system shall redirect the user to the detail page.
8. The system shall search only posts or spaces that include selected labels.

## Badge Requirements
1. The system shall be able to assign badges automatically.
2. While a user's total count of followers cross the limits, then the system shall give away related badge to the user.
3. The system shall calculate user's follower count.
4. When a username is displayed in any page, the system shall show related logo nearby.
5. The system shall give away badges with 3 level depending on the follower count: silver, gold, platinium
6. If any user reports a profile with fake followers, the system will report this to the system admin.

## Semantic Tag
1. The system should get the words and their codes from Wikidata as semantic tag.
2. When user create a post with a semantic tag, the system should show all possible meanings of the given keyword for semantic tag.
3. When user select a meaning of the given keyword tag, the system should assign that semantic tag to the post.
4. When a semantic tag is assigned a post, the system should save the semantic tag with the meaning of it and then assign to the post.
5. When user search a semantic tag in all tags, the system should show all possible meanings of the tag.
6. When user search posts by a semantic tag, the system should show all posts that have all possible meanings of the semantic tag.

## Recommendation Requirements

1. The system should recommend spaces to users based on their previous activity such as the spaces they have joined, contributed to, or interacted with, on the _?spaces page?_
2. The system should recommend posts to users based on their interests, activity, and contributions within the _?home feed?_
3. When a recommended post, space or another user shown to users by the system, there should be a mark on the recommended element that shows it is recommended.
4. The system should provide explanations for the recommendations provided to users, including the factors used in the recommendation algorithm.
5. The recommendation system should be efficient and scalable to handle a _large number of_ users, spaces, and posts.
6. The system should recommend users to users based on their the users they follow and her/his followers such as the second degree followers and followed users they have.

## Annotation Requirements 
* Functional Requirements

1. The system shall allow to add comments as annotation.
2. The system shall allow highlight selected parts of the post or post comment by user.
3. The system shall enable to show when the comment as annotation is added, and by who.
3. The system shall enable to be answered comments by user.
4. The system shall enable to add comments as annotation which is linked to the highlighted parts of the post.
5. The system shall allow adding comments as links and text as annotation.
6. The system shall enable to show existing annotations.
7. The system shall enable to be removed highlighted parts or comments by owner of annotations.
8. The system shall enable to keep annotations.
9. The system shall enable to display kept annotations in the post page.
10. The system shall allow to share the annotation as well as the replies.
11. The system shall allow to add some tags below the comment.
12. The system shall show the date of the comments linked to annotation and display them from newest to oldest.
13. The system shall show the username, who added the comment and replies under that.
14. The system shall allow to share the comment linked to annotation as public or private options.
15. When a user clicks on the highlighted text, the system shall display annotations dedicated to text.
16. Where user wants to see all comments, the system shall allow to show all annotations with a filtering option.

* Non-Functional Requirements

1. The system shall meet w3c web annotation standards.

