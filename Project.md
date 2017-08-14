## Description

There is always a dilemma of what to eat. This project aims to solve this dilemma by creating a social network around food. You can see what other people are eating or see which food items have most approvals(ya) and refusal(na), hence the name YaOrNa. 

## Problem Statement

The problem of finding the right thing to eat is faced daily by many people. People tend to lookout for reviews of food items but it is not widely available. Also, people usually love to know new items which are available or other people are trying out. This web app will allow users to know about new food items or share their feedback about a food item.

## Domain Objects

* Food: The food and its nutrition details
* Post: Post related to a food or any other post with an option to add current location
* Comment: Comment on a post
* User: the user, can be admin, user or a restaurant owner which can only post but cannot follow or add people

## Users
* ADMIN
  * Goals: Manage the website and perform CRUD operations.
  * Relation with other users:create,read, update, delete/block users
  * Relation with domain objects:create,read, update, delete domain objects

* USER
  * Goals: Create a post and comment or 'yaorna' a post.
  * Relation with other users: comment, upvote and downvote other users posts
  * Relation with domain objects: add post, comment or follow a user or 'yaorna'

* RESTAURANT
  * Goals: Post about new food item available
  * Relation with other users: comment, upvote and downvote other users posts by searching them, but cannot follow users
  * Relation with domain objects: add post or comment or 'yaorna'

Potential APIs: Google Maps API, Fatsecret API




