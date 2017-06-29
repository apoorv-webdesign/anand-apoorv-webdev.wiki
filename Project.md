## Description

The Internet has evolved to become a big marketplace where increasing number of users buy and sell things. There are lots of sites on the web which sell items and services. But, there does not exists a site which provide neutral and honest reviews of these products and services. This project aims to build a unified website where users can share their feedback and reviews of the products and services they have brought over internet.

## Problem Statement

The websites which sell products and services provide a section which has user reviews, but it is not helpful as it has star based rating system which does not makes sense in many cases. The text comment with these reviews are many a times sarcastic and not very helpful. This project will differentiate the reviews in two separate sections - yes (you are satisfied with the service and approve of it) and no (you are not satisfied with the service and disapprove of it).

## Domain Objects

* Product: the product and its properties
* Review: the review of the product i.e. yes or no and a comment/media supporting the review
* User: the user and the products user has reviewed, the response of those reviews(or credibility)

## Users
* Website Admin
  * Goals: Manage the website and perform CRUD operations.
  * Relation with other users:create,read, update, delete/block users
  * Relation with domain objects:create,read, update, delete domain objects

* Reviewer
  * Goals: Review/rate the products
  * Relation with other users: comment, upvote and downvote other users comments and reviews
  * Relation with domain objects: Review and rate the products and comment on other user's reviews

* Product Owner
  * Goals: Respond to the feedback/review from users
  * Relation with other users: comment, upvote and downvote other users comments and reviews
  * Relation with domain objects: comment and message users

Potential APIs: Amazon Product Advertising API




