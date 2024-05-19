## Delivery

The list of requirements for Sprint 2 can be found [here](https://git.chalmers.se/courses/dit113/2024/group-17/WearCast/-/wikis/Sprint-2#list-of-requirements).

The team managed to complete the extended requirements (R2-R4) from [sprint 1](https://git.chalmers.se/courses/dit113/2024/group-17/WearCast/-/wikis/Sprint-1#list-of-requirements), as well as R5, R7, and R8 from sprint 2. The team decided to scope down during the weekly meeting in week 8 of the project and one requirement (R6) became out-of-scope due to time constraints. (More details about the Sprint 2 [retrospective](https://git.chalmers.se/courses/dit113/2024/group-17/WearCast/-/wikis/Sprint-2-Retrospective) and reasons for scoping down can be found in the link)

## Learning Outcomes

In Sprint 2, we made significant progress on the user end (website) and implementing features related to requirements 2-8.

We mastered working with the EMQX MQTT broker to establish communication within our project. Additionally, most of the team members did a lot of research to improve their web development skills by learning HTML, CSS, and JavaScript, allowing us to build our user interface. Furthermore, we tackled the challenges of merging conflicts and practiced how to resolve them. To ensure clear communication and collaboration, we learned how to conduct effective merge reviews and write helpful comments. Additionally, we solidified our understanding of documentation practices which is the groundwork for maintainability of the project.

At the beginning of Spring 2, the team decided to utilize the Svlete (Javascript framework) and integrate its dependencies into our project in order to facilitate implementing the website's UI. This required all of the team members to do extended research on this framework. Finally, we managed to learn how to work with Svelte and successfully integrated its files into the project. However, after closer examination and more discussions in our group meeting, we observed that Svelte is more often used for reusability purposes rather than design and UI. We realized that Svelte was not adding more practicality to our project and it was not doing the functionality we wanted. We came to the conclusion that we did not want to continue using it and decided to implement and maintain the user end by only using HTML, CSS, and Javascript.

**In addition to the concepts used in Sprint 1 (find **[**here**](https://git.chalmers.se/courses/dit113/2024/group-17/WearCast/-/wikis/Sprint-1-Delivery-and-Challenges)**), we also used the following concepts from the course material in Sprint 2:**

* Merge Request:
  * Each branch was assigned to one person and the rest of the group could contribute to that branch. The merge requests were reviewed by a member who was not an assignee of that branch. 
  * Corresponding artifact: [Merged merge requests](https://git.chalmers.se/courses/dit113/2024/group-17/WearCast/-/merge_requests?scope=all&state=merged) on Gitlab
* Documentation:
  * The team has continuously documented the progress using different project management tools and software engineering methodologies. Some of them are the [GANTT](https://git.chalmers.se/courses/dit113/2024/group-17/WearCast/-/wikis/GANTT) chart, Kanban board (we used the issues board on Gitlab and Miro), [Software Architecture Diagram](https://git.chalmers.se/courses/dit113/2024/group-17/project/-/wikis/System-Architecture-Diagram), Wireframes for the UI, and comments in the code.
  * Corresponding artifact: Wiki and [README](https://git.chalmers.se/courses/dit113/2024/group-17/WearCast/-/blob/main/README.md) on Gitlab
* CI and Automated Build:
  * Continuous Integration (CI) automates integrating code changes into a central repository, facilitating early detection of conflicts. We implemented a basic form of CI by focusing on automated builds. For the web part of the project, npm streamlined building tasks like bundling, minification, and dependency management. For the Wio terminal and C++ code, we used Arduino CLI to configure the automated build. This initial step towards CI lays the foundation for a more comprehensive pipeline with automated testing and deployment in the future.
  * Corresponding artifact: CI pipeline of the project

## Challenges

Sprint 2 brought forth a series of challenges that our team actively addressed. One hurdle at the beginning of this sprint involved coordinating the simultaneous connection of all our sensors. This required meticulous planning and a deep understanding of the Wio Terminal's pin configuration to ensure accurate data collection.

Another significant challenge we tackled was establishing a CI (Continuous Integration) pipeline and automated build system. While the benefits of CI were clear – streamlined development workflow, faster feedback loops, and reduced errors – understanding how it works and getting started with the setup presented its own set of hurdles. Configuring the pipeline to seamlessly integrate with our development process and ensuring everyone on the team grasped its functionality demanded a lot of research, collaborative efforts, and clear communication.