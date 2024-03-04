# Software Requirements Specification (SRS) - Community Website

## 1. Introduction
The community website is intended to provide a platform for users to engage in discussions, share content, and connect with others in various communities. Users can register using nicknames and passwords, with optional provision to add personal details.

## 2. Requirements Specification

### 2.1 User Registration
- Users can register with the website using unique nicknames and passwords, its possible for users to add personal details, although this is not mandatory.

### 2.2 Community Membership
- There are no limitations on the number of users who can join a community.
- Users can search for communities and apply search filters to refine results.

### 2.3 Moderation
- Communities have moderators who can take action against offensive content, including kicking or banning users.
- Owners of communities have authority to remove moderators, but moderators cannot remove owners. Moderators can only take action against users.

### 2.4 Archiving
- If a community is deleted by its owner, it is archived rather than permanently lost.

### 2.5 Voting System
- Users can upvote and downvote comments and posts made by other users.

### 2.6 Reporting System
- A reporting system is in place to report offensive and racist content.

### 2.7 User Following
- Users can follow other users without limitations on the number of users to follow.

### 2.8 Community-specific Post Types
- Communities can have specific types of posts tailored to their topics or purposes.

## 3. Non-functional Requirements



### 3.1 Performance
- The system should be able to handle a large number of users and communities simultaneously.

### 3.2 Security
- User authentication and data privacy measures should be implemented to protect user information.

### 3.3 Usability
- The interface should be intuitive and user-friendly, facilitating easy navigation and interaction.

### 3.4 Reliability
- The system should be reliable, ensuring minimal downtime and data loss.

## 4 Data Storage
- Data storage and management mechanisms should be implemented to store user details, community data, posts, comments, and voting records securely.

## 5. Acceptance Criteria
- The system should meet the specified requirements and be tested thoroughly before deployment.
- The website should be responsive and accessible across different devices and browsers.

## 6. Assumptions and Constraints
- It is assumed that users will abide by community guidelines and terms of service.
- Constraints may include legal regulations regarding user-generated content and privacy laws.

# Mock-up Scenarios

## Moderation and Interaction Flowchart

- User engages with the community.
- User notices a post containing offensive content.
- User promptly reports the post using the reporting system.
- Moderators of the community receive the report.
- Moderators review the reported post.
- Moderators take action by:
  - Removing the offensive post.
  - Warning the user responsible.
![image](https://github.com/Stroggification/FeridunAkyl/assets/110213913/86f189f9-e624-4d4b-8d6d-a55f25011477)

  