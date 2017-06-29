# PyBossa Schedulers

PyBossa is a crowdsourcing framework. It's main purpose is to crowdsource work among a set of users to get the work done effectively and efficiently. Users add any work which has to be crowd-sourced as a project. Then tasks are uploaded to the project which is then distributed by PyBossa Schedulers among the available users based on some algorithm corresponding to the selected scheduler.

PyBossa provides three schedulers for the project admin to choose from viz.
* **Depth First Scheduler**

1. It sends the tasks in the order that were created, first in first out.
2. Users (anonymous and authenticated) will only be allowed to participate once in the same task. Once a user has submitted a Task Run (or answer) for a given task, the scheduler will never send that task to the same user.
3. It will send the same task until the Task Redundancy is achieved. In other words, if a task has a redundancy value of 3, the task will be always sent until those 3 answers have been submitted. Once the 3 answers have been collected, the task will be marked as completed and it will not be sent again.
4. When a user has submitted a Task Run for a given task, the scheduler will send to the same user the next task.
5. This scheduler allows the usage of _orderby_ and _desc_ arguments via the `api/projectID/newtask` endpoint.
6. From the point of view of the project, the scheduler will be trying to complete (get all the answers requested by the Task Redundancy value) all the tasks as soon as possible.

* **Breadth First Scheduler**

1. It sends the tasks in the order that were created, first in first out.
2. It sends always first the task with the least number of task runs in the system.
3. From the point of view of the project, the scheduler will be trying to obtain as soon as possible an answer for all the available tasks.

* **Random Scheduler**

1. It sends a task randomly to the users.
2. A user (authenticated or anonymous) can receive the same task two or more times in a row.
3. It ignores the Task Redundancy value, so tasks will be never marked as completed.
4. From the point of view of the project, the scheduler will be sending tasks randomly.

## The Custom Scheduler

All of the existing schedulers take into account the completion of the project based on the tasks available and the task redundancy. However, the ability of user is not taken into consideration while distributing tasks among them. 

The custom scheduler is built on this very consideration. A user is evaluated to start with by asking the user to attempt a **********Quiz**********. The quiz will have questions where in users will be asked to tag images, audio clips, videos and documents. The quiz will be created by the creator of the project. The creator is free to ask any kind of questions which will help us know in the user's potential to tag the available digital resource.

**NOTE:** As this project is part of the National Virtual Library of India (NVLI), tasks to tag and caption digital resource are only supported. Hence, the quiz will have questions related to tagging digital resources only.

After attempting the quiz, the user will be evaluated based on his or her responses. The scores will be calculated according how well the user is able to tag resources of the four categories (Images, Audio, Video, PDF). 

* **Scheduler Algorithm**

1. The scheduler will distribute only those tasks which the user is best at depending on the score he or she has achieved in the quiz.
2. Once a user has submitted a response(Task Run) for a given task, the scheduler will never send that task to the same user.
3. It will send the same task to different users until the Task Redundancy is achieved. In other words, if a task has a redundancy value of 3, the task will be always sent until those 3 answers have been submitted. Once the 3 answers have been collected, the task will be marked as completed and it will not be sent again.
4. When a user has submitted a response(Task Run) for a given task, the scheduler will send next task to the same user.
5. The scheduler will be trying to get all the Task Runs for available tasks as soon as possible.

## More on the Quiz Module

Quiz is used to evaluate the user to facilitate proper distribution of work among qualified users. 

The system has provision for adding more than one quiz to any project. A quiz currently supports multiple choice questions. Any number of questions can be added to the quiz. 

### Creating a new quiz

1. If you have not created a project, create a project by clicking on **CREATE** button.
2. If a project is already created, go to **My Projects** in your profile and select the project to which you want to add the quiz to.
3. Click on the **CREATE QUIZ** button as shown.
4. Give a name to your quiz and click on **SUBMIT**
5. The following interface will be shown where you can add questions to the quiz.
6. Add the question, four options and the correct answer for each question. You can also upload any image, audio, video or PDF to your question.
7. Click on **ADD** to add a new question. If all questions are added, click on **SUBMIT**.

Only the project admin will have access to create quiz(s) for the corresponding project.
A contributor will have to attempt one quiz before contributing to that project.



 




