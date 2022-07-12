# COINSTAC

> Decentralized Analyses Made Easy

COINSTAC is software to foster collaborative research, removing large barriers to traditional data-centric collaboration approaches. It enables groups of users to run common analyses on their own machines over their own datasets with ease. The results of these analyses are synchronized to the cloud, and undergo aggregate analyses processes using all contributor data. Decentralized pipelines allow for distributed, iterative, and feature rich analyses to be run, opening new and exciting capabilities for collaborative computation. If also offers data anonymity through differential privacy algorithms, so members do not need to fear PHI traceback.

Let's do research!

# Team
This section contains our current team members and their preferred roles and responsibilities on this project. This information can be used to find the right kind of help and to know who to assign [Github Issues](https://github.com/trendscenter/coinstac/issues) to.
- [Paul Prae](https://github.com/praeducer/), _Technical Project Lead and Data Platform Architect_: As a tech lead, Paul enjoys being a success coach. He helps people have fun while building quality software products. As an architect, Paul enjoys working in cloud and data operations. On COINSTAC, his current focus areas are implementing agile software development processes and bringing new innovations to COINSTAC's cloud architecture.

- [Dylan Martin](https://github.com/dylanmartin/), _Software Engineer_: Dylan enjoys application development, architecture planning and integrating cloud services.

- [Ross Kelly](https://github.com/rssk/), _Lead Software Engineer_: Ross does Coinstac's technical design and planning, and enjoys architecting systems and data sharing.  

- [Sandeep Panta](https://github.com/spanta28/), _Software Development Manager_: Sandeep is experienced with various pre-processing pipelines, familiar with research tools used in the neuroscience community, data standardization projects like BIDS, big data sets and challenges to comparing results derived from various collection protocols and processing techniques. First author on 2 machine learning papers: [A Tool for Interactive Data Visualization: Application to Over 10,000 Brain Imaging and Phantom MRI Data Sets](https://www.frontiersin.org/articles/10.3389/fninf.2016.00009/full) and [Classifying handedness with MRI](https://www.sciencedirect.com/science/article/pii/S2666956021000556). He enjoys researching and developing new features for software that can further big data collaborative research, solving data standardization challenges, converting algorithms from research publications to easy to access software tools for the community, automating tedious pre-processing pipelines and quality control metrics for large datasets and creative problem solving in general. 

# Project Management Resources
We are using Github's [Project](https://docs.github.com/en/issues/trying-out-the-new-projects-experience/about-projects) and [Issue](https://docs.github.com/en/issues) features to manage our software development lifecycle. You can find concrete ways to contribute, or simply follow our work, on our project management dashboards:
- The [Application Development Dashboard](https://github.com/orgs/trendscenter/projects/2/views/1) tracks our day-to-day software application development work.
- The [Technical Leadership and Architecture Dashboard](https://github.com/orgs/trendscenter/projects/5/settings) tracks our future plans and technical architectures.
- The [Cloud Development Dashboard](https://github.com/orgs/trendscenter/projects/3/views/1) tracks issues related to our cloud infrastructure.

Note: We are currently considering merging these three boards to a single COINSTAC project board to create a more cohesive experience for our team. Themes like "Product Planning", "Technical Architecture", and "Cloud Operations" would then become their own Milestones. 

You can learn more about Github's new project management features in [this video](https://youtu.be/SI1ra-XHWHM). 

## Project Milestones
We organize our Product Roadmap into Github [Milestones](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones). Here are our current focus areas:
- [User Experience](https://github.com/trendscenter/coinstac/milestone/11)
- [DevOps](https://github.com/trendscenter/coinstac/milestone/13)
- [Documentation](https://github.com/trendscenter/coinstac/milestone/15)

A goal of ours is to scope each Milestone as a six-week effort. 

## Project Management Approach
We do not strictly follow any particular agile methodology or formal software development process. Instead, we pull from many of our collective experiences to work in a way that feels good to the individuals on our team.

### Agile Software Development Activities
Here are the activities we perform for each Milestone:
- _Retrospections_ on how we can build better software and have more fun along the way. We ask the full team "What did we do well?" and "What can we do better?" Learn more about retrospections [here](https://www.atlassian.com/team-playbook/plays/retrospective). 
- _Requirements Analysis_ where we document tasks we want to accomplish. This is often divided into technical requirements and user requirements.
- _Feasibility Study_ to determine issue priority (a combination of urgency and importance), complexity (how hard it is), estimation (how long it’ll take), and assignment (who’s gonna do it).
- _Technical Architecture Sessions_ where we design technical solutions to address our requirements. We also plan to run [well-architected reviews](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) after our architectures are implemented. 
- _Creative Design Sessions_ where we mock up the user experience of the application. 

Next, we'll list some methodologies and processes that inspire our activities.

### Reference Software Development Lifecycle
1. Phase 1: Requirements analysis
2. Phase 2: Feasibility study
3. Phase 3: Design
4. Phase 4: Coding
5. Phase 5: Testing
6. Phase 6: Deployment
7. Phase 7: Maintenance
![image](https://user-images.githubusercontent.com/4081511/163874886-8f87744a-f231-4363-9a14-78864de55ca0.png)

[Learn more here](https://www.guru99.com/software-development-life-cycle-tutorial.html).

### Reference Data Science Lifecycle
Though COINSTAC itself is a distributed software application, it is used by researchers and computation authors to perform data science. Understanding the challenges our researchers face in their work is important to us. We want to build our application in a way that accommodates how they like to work too. For example, we are often actively developing COINSTAC while data science lifecycles (aka research) is in progress. Understanding these lifecycles can help our engineers and scientists collaborate more effectively. 

A best practice data science lifecycle we refer to is Microsoft's [Team Data Science Process](https://docs.microsoft.com/en-us/azure/architecture/data-science-process/lifecycle). The TDSP lifecycle is composed of five major stages that are executed iteratively. These stages include:

1. [Business understanding](https://docs.microsoft.com/en-us/azure/architecture/data-science-process/lifecycle-business-understanding)
2. [Data acquisition and understanding](https://docs.microsoft.com/en-us/azure/architecture/data-science-process/lifecycle-data)
3. [Modeling](https://docs.microsoft.com/en-us/azure/architecture/data-science-process/lifecycle-modeling)
4. [Deployment](https://docs.microsoft.com/en-us/azure/architecture/data-science-process/lifecycle-deployment)
5. [Customer acceptance](https://docs.microsoft.com/en-us/azure/architecture/data-science-process/lifecycle-acceptance)

    
![image](https://user-images.githubusercontent.com/4081511/163875204-5281411d-8ec2-4e16-93f5-a49b219fc4e8.png)

> The TDSP lifecycle is modeled as a sequence of iterated steps that provide guidance on the tasks needed to use predictive models. You deploy the predictive models in the production environment that you plan to use to build the intelligent applications. The goal of this process lifecycle is to continue to move a data-science project toward a clear engagement end point. Data science is an exercise in research and discovery. The ability to communicate tasks to your team and your customers by using a well-defined set of artifacts that employ standardized templates helps to avoid misunderstandings. Using these templates also increases the chance of the successful completion of a complex data-science project.
