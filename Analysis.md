# Space 

## Space Roles

Space maybe private or public. If a space is private, it will be invitation only. If its public, a user may join with intend.

### Owner 
* Able to delete/add posts to the space
* Able to assign/unassign moderator amoung 
* Able to delete space
* Able to accept/remove contributers 

### Moderator
* Able to delete/add posts to the space
* Able to accept/remove contributers 


### Contributer
* Able to follow the related space
* Able to add content

# Badge

Badge type will be based on space requirements such as follower, like etc. . Depending on the like count we will give away related badge and we will show this badge nearby user's name.

First we are going to give away badges depending on the follower count
* Bronze: 2
* Silver: 3
* Gold: 4 

# Semantic Tag

Current tag feature will be evaluated. We will try to get "semantic" meaning of tag from Wikidata via API.
* Post will have tags and these tags may or may not have semantatic meaning.
* When we are searching the "tag" even if we did not choose any semantatic meaning, bring all related results without checking its meaning.
* When a user create a post with unique tag , user may try to match its semantatic meaning with Wikidata 
* When we searching a tag, we will try to find related tag with its semantatic meaning 
* When we try to catch its meaning, we will match it with its code and meaning via Wikidata



# Explore

## Scoring Mechanism for Explore Function

Liked by Followings
* For each person who liked the post, check if they are in the list of followings.
* If the person is a following, increase the score more.


Bookmarked by Followings

* For each person who bookmarked the post, check if they are in the list of followings.
* If the person is a following, increase the score more.


Created by Followings
* Check if the post owner is in the list of followings.
* If the post owner is a following, increase the score.

Recency
*Calculate the number of days since the post was created.
* If the post was created today, increase the score more.
* If the post was created within the last 7 days, increase the score.
* If the post was created within the last 30 days, increase the score much less.

Comments by Followings

* Check each comment on the post and see if the commenter is in the list of followings.
* If the commenter is a following, increase the score by 16; otherwise, increase it by 8.

Space Related
* Check if the post title or description includes a space name owned, moderated, or subscribed by the user.
* If a match is found, increase the score.

Non-Semantic Labels
* Check each non-semantic label of the post and see if it matches a space name subscribed by the user.
* If a match is found, increase the score.

Annotations
* Add score for each annotation, regardless of the content, as it represents an interaction.

Annotations Related to User's Space
* Check each annotation on the post and see if the annotation body matches a space name subscribed by the user.
* If a match is found, increase the score of recommendation.


