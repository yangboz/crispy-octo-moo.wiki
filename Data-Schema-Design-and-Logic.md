This article discusses how to model data entities in the application. Currently, we have the following entities:

UserProfile

UserPosts

UserTaxEvents

UserDeals

There is an issue on how to store the extracted data from UserPosts. More fundamentally, the issue is about how model people. There are two entities that define people, status and action (other dimensions are possible, but we focus on a feasible scheme to solve our problems). A status is an individual's being. An action is a behavior associated with an individual's certain status. An individual can have different statuses at different period of time, or at the same period of time. For example, one can be a student, a worker, a retiree, a senior citizen through his/her life; one can also be a worker, a parent, a child, a student, etc. at the same time. Each status is defined on a certain time window. The action is associated with a status. For example, a person purchased a house, it is an action associated to that person's family member status. A person's job relocation is associated to that person's worker status. It should also be noted that a status is attached to a social cluster on which the status is derived. For example, family, work, collage, friends are social clusters, each cluster has its attributes. A status is characterized by what attributes an individual possesses in that cluster. 

A tax event is a consequence of a person's status, action and tax law. 

In terms of implementation, the Facebook profile captures current and past status information. However, the profile data structure does not offer an easy way to label status, which makes the association of actions to a status difficult. 

A possible scheme:

1. Define social clusters
1.1）Family
1.2) Work

2. Define status
2.1) Cluster ID
2.2) Begin and end time

3. Define actions
3.1) Status ID
3.2) Action type
3.3) Action time


This means we need to disassemble the FB profile to map to the above structure.