# Module 4 Project

## Flatiron School - NYC 

## Data Science Immersive - Jan 28th, 2019 Cohort

## Contributors - [Luke Borsare](https://github.com/eb9982) and [Derrick Lewis](https://github.com/lewi0332)

### 

The requirements of this project are to use one of the following topics covered in module 4 to build a model.

- Time Series
- Recommendation Systems
- Clustering
- Deep Neural Networks
- Convolutional Neural Networks

We will test several models and feature engineering practices to determine the best application for this domain. 


## A Social Media Influencer Recommendation 

We connected with [Fohr](http:www.fohr.co) to assist this business with a real world problem.  Fohr connects retail fashion brands with social media influencers with the intention to develop an advertising relationship. Influential social media accounts use their channels to promote products to their followers and Fohr connects influencers to new brands. These relationships are becoming a core strategy of modern marketing efforts and creates a more engaged and credible endorsement. However, while the resulting endorsement is more impactful, it is also smaller in reach and requires a lot of labor to discovering the right brand/influencer match. 

Fohr asked to create a more sophisticated recommendation system which could speed up the search process for brands looking for new social media accounts to work with.  

To solve this problem we have data from each post of the social media accounts that participate with Fohr. This includes: 

- User Birthday
- User Gender
- Post Time
- Post Followers
- Post Likes
- Post Interactions
- Post Comments
- Post Caption
- Post Mentions
- Post Hashtags

Additionally with each post is an implicit category that has been selected by each user:

- Beauty 
- Photography
- Illustration
- Vlog
- Food
- Artist
- Musician/DJ
- Tech
- Parenting
- Entertainment
- Fitness
- DIY
- Health/Wellness
- Automotive
- Home Decor
- Art/Design
- Travel
- Fashion
- Lifestyle
- Menswear
- Models
- News
- Personal Style

### Problem: Given 'User X' find a specified quantity of users who look similar. 

While the business' site has filtering capabilities, we believe we can use Machine Learning techniques to create a more sophisticated correlation not simply on each users demographics, but on a complex set of features that will include a mathematical representation of each users captions using Natural Language Processing. 


