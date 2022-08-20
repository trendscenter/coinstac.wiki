A compound of development (Dev) and operations (Ops), DevOps is the union of people, process, and technology to continually provide value to our end users and fellow developers.

What does DevOps mean for teams? DevOps enables formerly siloed roles—development, IT operations, quality engineering, and security—to coordinate and collaborate to produce better, more reliable products. By adopting a DevOps culture along with DevOps practices and tools, teams gain the ability to better respond to customer needs, increase confidence in the applications they build, and achieve business goals faster.

> This page is where we plan the software development lifecycle of our DevOps solutions. 

# Key Resources
- [DevOps KanBan](https://github.com/orgs/trendscenter/projects/2/views/3)
- [DevOps Current Phase Milestone](https://github.com/trendscenter/coinstac/milestone/13)
- [DevOps Future Phase Milestone](https://github.com/trendscenter/coinstac/milestone/14)

# Milestone Goals
## Technical Goals
- Design a new approach to CI/CD, continuing to leverage CircleCI and Docker. Solve for one deployment environment first such as for testing. Also, do a phased architecture approach that describes what we should do immediately versus the long-term.
- Design a new approach to Multi-Stage Deployment, focusing on a one-click-deploy QAT environment using Terraform.
- Design a new approach to container management with a goal to start following better patterns.
- Design a new approach to decouple the back-end packages from the front-end packages.
- Design a new approach to decouple the pipeline manager from the rest of the backend packages. 
- Write infrastructure-as-code (IaC) to implement all designs.
- Use the new IaC to deploy new dev, QAT, and prod environments. We can then have multiple environments spun up that we can easily tear down and rebuild.

## Business Outcomes
- Establish better patterns for separating concerns through decoupling. This will allow our devs to work for effectively and efficiently. 
- Architect the underlying infrastructure to serve the software application better. This will allow us to optimize cost, performance, and scalability better. 
- We can cost optimize our cloud usage using elastic approaches. We pay for only what we use better and have more options on where we deploy things.
- We can cost optimize our cloud usage by purchasing reserved instances.
- We can save money by creating a flexible solution to deploy to on-prem as needed. 

## Example Use Cases
- With the pipeline manager and computations, we can leverage more elastic cloud services by decoupling them from the other backend services. This will allow us to distribute the load better and handle more expensive computations on bigger data. 
- We can give the computations capabilities that the other back-end services wouldn't leverage anyway.