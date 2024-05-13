## Delivery

The list of Sprint 1 requirements can be found [here](https://git.chalmers.se/courses/dit113/2024/group-17/WearCast/-/wikis/Sprint-1#list-of-requirements).

By the time of delivery for sprint 1, the team managed to complete requirement 1 despite all the challenges with getting started with Wio Terminal and connecting to the MQTT broker. Requirements 2-4 were extended to sprint 2.

## Learning Outcomes

In Sprint 1 we learned how to use new platforms and gained experience in using different programming languages. Even though the team faced several challenges, we stayed proactive, sought solutions, and improved our skills. We learned about working with the Wio terminal, improved our skills by working with Git and Visual Studio Code, and also got basic knowledge of C++ and Arduino IDE. Sprint 1 had the team discover the power of research. Overall it taught us the importance of adaptability and being prepared to handle unknown obstacles as we continue developing our project. 

**We used the following concepts from lectures and course material:**

* **Requirement Tracing**:
  * We created a branch for each feature (i.e. user story) and mentioned the corresponding requirement of each issue in its description. Each milestone covers specific issues and requirements that were mentioned under each milestone.
  * Corresponding artifact: Milestones and [issues](https://git.chalmers.se/courses/dit113/2024/group-17/WearCast/-/issues/?sort=created_date&state=all&first_page_size=20) on Gitlab repository.
* **Acceptance Criteria**:
  * Each issue includes 2-4 acceptance criteria that elaborate on the corresponding user story and specify more detail. An issue cannot be closed until all the acceptance criteria are met.
  * Corresponding artifact: Acceptance Criteria of issue #1
* **Vertical slicing**:
  * Each user story covers all the layers of a feature including backend, connectivity, and frontend and no two user stories are dependent on each other. More specifically, each user story covers the connectivity part, Wio terminal display, and website display.
  * Corresponding artifact: List of requirements for sprint 1.
* **Git Workflow**:
  * We used the “add, commit, push '' approach, did not push code directly to main (except for the Wio skeleton),  and did not merge a feature branch to main until all the acceptance criteria of the corresponding issue were fulfilled. The issue was closed after merging its branch to main.
  * Corresponding artifact: Issues on Gitlab
* **MQTT**:
  * Our system follows the Pub-Sub pattern for connectivity between the Wio terminal and the website using the public EMQX MQTT Broker. MQTT is a PubSub protocol that we use to be able to publish the data from sensors and subscribe to that data from the web end.
  * Corresponding artifact: System architecture diagram + demo of MQTT communication.

## Challenges

During sprint one our group encountered several challenges regarding how to work with the Wio terminal and the sensors. As we were experimenting with hardware-software integration for the first time, we invested significant time in researching resources and understanding how to connect the Wio terminal and sensors, figuring out the most suitable language for our project and conducting thorough testing to evaluate their compatibility with our goals. We also found it somewhat difficult to write clear and comprehensive requirements, user stories and acceptance criteria due to our limited understanding of the project while still being in the elaboration phase. Integrating the temperature data into the website and ensuring compatibility across the Wio terminal and the browser turned out to be more challenging than expected.