## Space Page  
1. When a registered user clicks to "Create Space" button, user shall provide name, description and choose public or private space type.  
2. Public spaces shall be accessible via a search by all users providing a space name.  
3. Public spaces shall be joinable by any user.  
4. Private spaces shall be joinable by moderator invitation only.  
5. When a user clicks to join button, s/he shall become a contributor.  
6. Spaces shall allow users to share posts.  
7. Spaces shall allow user interaction via comments and likes.  
8. A post on a space shall have title, description, link, platform and label.  
9. A user creating the space shall have owner authority for that space.
10. Owner shall be able to assign moderator roles to contributors.  
11. Owner shall be able to delete space.
12. Owner shall be able to kick / ban any user from a space.  
13. Owner shall be authorized to perform any operations available for moderators and contributors.
14. Moderator shall be able to approve other users requests to join private spaces.  
15. Moderator shall be able to delete other users' post.
16. Moderator shall be able to kick / ban any contributor user from a space. 
17. Moderator shall be authorized to perform any operations available for contributors.  
18. A contributor shall be able to post on a space.
19. A contributor shall be able to view other posts on a space.
20. A contributor shall be able to like / bookmark or comment on other posts on a space.
21. A contributer shall be able to send request to contribute a private space.  

## Search Requirements
1. The system shall have a search option for posts, spaces, and users.
2. The system shall list related results in by creation date.
3. The system shall list related results in ascending order.
4. The system shall separate search functionality by spaces, posts, tags, annotation and users.
5. The system shall be able to search multiple options at a time.
6. When a user searches a keyword without any additional selection, the system shall search for all spaces,posts and users.
7. The system shall prevent malicious scripts to run on the server.
8. The system shall show a loading spinner until the search request is resolved or rejected.
9. The system shall display the total count of search results.
10. When a user clicks on a search results card, the system shall redirect the user to the detail page.
11. The system shall search only posts or spaces that include selected labels.

## Badge Requirements
1. The system shall be able to assign badges automatically.
2. While a user's total count of followers cross the limits, then the system shall give away related badge to the user.
3. The system shall calculate user's follower count.
4. When a username is displayed in any page, the system shall show related logo nearby.
5. The system shall give away badges with 3 level depending on the follower count: silver, gold, platinium
6. If any user reports a profile with fake followers, the system will report this to the system admin.

## Semantic Tag
1. The system should be integrated with the Wikidata to get words and their codes that could be a semantic tag in the project.
2. The user shall create a post with a semantic tag.
3. The system should show possible meanings of the given keyword for semantic tag in searching tag screen.
4. The user shall select a meaning of the given keyword tag in adding tag screen.
5. The system should assign the selected meaning of the given keyword as semantic tag to the related post.
6. The system should save the semantic tag with the meaning of it and then assign to the post.

## Annotation Requirements 
* Functional Requirements

1. The system shall allow to add text & image annotations on the post detail page by users.
2. The system shall allow highlight selected parts of the post description on the post detail page and annotate to the highlighted part by user.
3. The system shall allow add image annotations by user on the post detail page.
4. When a user clicks on the show text annotation button, the system shall display highlighted parts of the post description on the post detail page.
5. When a user clicks on highlighted text, the system shall display related text annotations on the post detail page.
6. The system shall enable to delete  added text annotations by owner of the annotation on the post detail page.
7. When a user clicks on the show image annotation button, the system shall display image annotations and their created times on the post detail page.
8. When a user click to cancel button while adding annotation, the system shall cancel the process.
9. When a user clicks to the hide text annotation button, the system shall hide text annotations and highlighted parts of the post description.

* Non-Functional Requirements

1. The system shall meet w3c web annotation standards.
2. The system shall save annotations to the annotation database.

## Recommendation Requirements

1. The system should recommend spaces to users based on their previous activity such as the spaces they have joined, contributed to, or interacted.
2. The system should recommend posts to users based on their interests, activity, and contributions.
3. When a recommended post, space or another user shown to users by the system, there should be a mark on the recommended element that shows it is recommended.
4. The recommendation system should be efficient and scalable to handle a _large number of_ users, spaces, and posts.
5. The system should recommend users to users based on their the users they follow and her/his followers such as the second degree followers and followed users they have.
