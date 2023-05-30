## Space Page  
1. When a registered user clicks to "Create Space" button, the user shall provide a name, and description and choose a public or private space type.  
2. Public spaces shall be accessible via a search by all users providing a space name.  
3. Public spaces shall be joinable by any user.  
4. Private spaces shall be joinable by moderator invitation only.  
5. When a user clicks to join button, s/he shall become a contributor.  
6. Spaces shall allow users to share posts.  
7. Spaces shall allow user interaction via comments and likes.  
8. A post on a space shall have a title, description, link, platform, and label. 

## User Roles 
1. A user creating the space shall have owner authority for that space.
2. Owner shall be able to assign moderator roles to contributors.  
3. Owner shall be able to delete space.
4. Owner shall be authorized to perform any operations available for moderators and contributors.
5. Moderator shall be able to approve other users' requests to join private spaces.  
6. Moderator shall be able to delete other users' posts.
7. Moderator shall be authorized to perform any operations available for contributors.  
8. A contributor shall be able to post on a space.
9. A contributor shall be able to view other posts in a space.
10. A contributor shall be able to like / bookmark or comment on other posts in a space.
11. A contributor shall be able to send a request to contribute to a private space.  

## Search Requirements
1. The system shall have a search option for posts, spaces, and users.
2. The system shall list related results by creation date.
3. The system shall list related results in ascending order.
4. The system shall separate search functionality by spaces, posts, tags, annotation, and users.
5. The system shall be able to search multiple options at a time.
6. When a user searches a keyword without any additional selection, the system shall search for all spaces, posts, and users.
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
1. The user shall be able to create a post and associate it with multiple semantic tags.  
2. When creating a post, the system shall provide an option to add a semantic tag to the post.  
3. The system should integrate with Wikidata to retrieve words and codes respectively that can be used as semantic tags in the post.  
4. The system shall provide a search functionality to retrieve possible meanings of a given keyword for a semantic tag.  
5. The search results shall display the descriptions of the keyword retrieved from Wikidata.  
6. The user shall be able to select a specific meaning for a semantic tag from the search results.  
7. The system shall provide a user-friendly interface for selecting the desired meanings for the semantic tag.  
8. The system shall save the semantic tag along with its description and query id in the database.  
9. After selecting a meaning for a semantic tag, the system shall assign the selected meaning to the related post.  
10. The association between the post and the semantic tag shall be stored in the system's database.  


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
