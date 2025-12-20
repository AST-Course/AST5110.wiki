In this document, I provide a detailed overview of the assessments and evaluations for the course. The purpose of this document is to familiarize students with the course structure, which differs from many traditional formats, and to explain the motivation behind the chosen teaching and evaluation methods.

## Course Structure

The course is organized around two primary components:
1.	Tasks
2.	Mini-Project

### Format of Lectures and Tutorials

As an adjunct professor based in the United States, I have adapted the course structure to accommodate the geographic distance. The lectures will be performed on-site intensively over a two-week period, with sessions lasting 3–4 hours each day, during which we will cover both theoretical material and practical tasks.

Following this period, students will engage in weekly small-group meetings (30 minutes each), conducted remotely. A local assistant teacher will be available at the Institute of Theoretical Astrophysics, while I will remain accessible via email, Slack, Zoom, or other online platforms as needed. These weekly tutorials will support task revision, troubleshoot coding issues, and provide guidance for mini-project development.

Students are not expected to complete the tasks during the initial two-week lecture period. Task completion may extend over several months. To support this process, I may organize an additional longer Zoom session midway through the semester to revisit and reinforce the second half of the tasks if requested.

## Tasks

To proceed to the mini-project assessment, students must successfully complete a minimum number of required tasks. The tasks are designed as "trial-and-error" exercises to deepen understanding of the underlying theory through practical coding challenges.

Given the nature of coding, errors and bugs are expected. Each task submission will be reviewed and returned with comments. Students are encouraged to revise and resubmit their work, iterating until a satisfactory level of understanding and correctness is achieved. Weekly meetings will help address and resolve any outstanding issues.

In addition to the required tasks, there are “optional tasks”:

•	PhD students (AST9110): Completion of optional tasks is mandatory. The course is evaluated on a pass/fail basis.

•	Master’s students (AST5110): Optional tasks are not required, but completing them can enhance final grades.

This approach ensures all students meet a minimum standard, while offering opportunities for those seeking a deeper or broader understanding.

### Task Content Overview

Tasks will cover:
•	Function discretization and convergence analysis

•	Stability assessment using Burger’s equation and different spatial derivatives

•	Time advancement methods and validation tests

•	Introduction of a Continuous Integration (CI) pipeline for reliability

•	Von Neumann stability analysis to determine timestep constraints

•	Implementation of explicit, semi-implicit, and implicit schemes

•	Operator splitting and numerical methods for diffusive terms

All tasks build toward preparing students for the mini-project.

## Mini-Project

The mini-project begins with all students implementing a basic one-dimensional hydrodynamic (HD) code from scratch, tested using a Sod shock tube. From this common foundation, students can tailor their projects according to their interests by:

•	Extending to higher dimensions (2D or 3D)

•	Adding new physics (e.g., thermal conduction, radiation, ionization, recombination)

Students are encouraged to align the mini-project with their master’s or PhD research interests when applicable. The mini-project offers opportunities for optional enhancements, such as incorporating additional physical processes or conducting numerical experiments.

### Curriculum Focus

Throughout the course, students will:

•	Develop skills in operator splitting and stability analysis

•	Implement and validate hydrodynamic models, particularly in stellar and solar atmospheric contexts

•	Adapt models to broader astrophysical scenarios upon request

## Peer-to-Peer Learning

Collaboration among students is strongly encouraged. Sharing experiences, discussing challenges, and exploring different approaches to coding and analysis are integral to the learning process. Group meetings will occasionally feature student-led presentations to showcase diverse solutions and foster peer learning.

The final presentation also serves as a platform for students to share their work and gain exposure to different project implementations and problem-solving strategies.

### Course Materials and Tools

The course will primarily use Python for all tasks and projects. While students are permitted to use other programming languages, doing so may require additional effort and coordination.

Two Git repositories will support the coursework:

•	nm_lib: A Python library where students will contribute their functions.

•	Notebooks Repository: Contains Jupyter Notebooks organized into:

    o	Notebooks/ – Exercises, examples, and projects

    o	AST5110.wiki/ – Comprehensive documentation on course topics

Students will also gain practical experience with version control systems, including Git workflows (commits, branches, merge requests) and continuous integration testing.

## Task Submission and Revisions

Students will have multiple opportunities to demonstrate their understanding of the tasks. This can be through brief written descriptions, discussions during tutorials, or summaries in the final presentation. If something has been discussed and I find it relevant, I will suggest adding it to the written description of the tasks so that it gets reflected in what they have shown.

The connection between tasks and the mini-project is important: progress in tasks will build on understanding and adding material to the mini-project. Students will iterate on their submissions until the minimum level of comprehension and correctness is achieved.

## Final Presentation

Students will present their mini-projects in a public seminar attended by their peers. The presentation will not only summarize their work but also expose others to different approaches and project variations.

Students are allowed to ask questions at the end. These questions 
and answers will not be part of the final evaluation. Still, they are meant to help you learn to participate in future discussions, presentations, and similar activities. It is very common in science that this is an important way to present the results to the community. I will also be free to ask questions and make clarifications if necessary. 

The presentation format should ideally include:

1.	Table of contents
2.	Overview of selected tasks: if interested in sharing some of them. 
3.	Presentation of relevant equations: The best way to understand what is in any numerical code is to look at the equations and see if physical processes are included.  
4.	Code structure and design: Each student may have a very different implementation, some may use a stateful class, others simple stateless functions called in a pipeline.
5.	Numerical schemes and techniques employed
6.	Testing and validation strategies: Share your experience with how you test, report bugs, and provide solutions if successful. You are also welcome to present cases where you did not find the solution. 
7.	Simulation analysis and applications

Students uncomfortable with public presentations may request a private session with the instructor and assistant teacher or submit a self-contained slide presentation accompanied by the relevant code and results.

## Timeline and Deadlines

While flexibility is built into the course to accommodate the complexity of coding and debugging, an ideal timeline is as follows:

•	Within two months after lectures: Completion of required tasks

•	Until three weeks before final presentations: Optional tasks can continue

•	Final week of the course: Student presentations. I expect to be on-site. 

Attendance at all presentations is encouraged. Any scheduling conflicts should be communicated in advance for alternative arrangements.

After each presentation, students will receive immediate feedback and their preliminary evaluation.

## Evaluation

The grading criteria are as follows:

•	C/D grade: This is the very minimum to pass the course. Completion of required tasks and the basic mini-project (1D HD code fully validated).

•	B/A grade: Completion of optional tasks and/or an extended mini-project, demonstrating a deeper understanding and more advanced skills.

Evaluation will consider the tasks, final project, oral presentation, quality of code, validation efforts, and depth of analysis. Students will be assessed individually based on their unique project development and contributions. The tasks can contribute 30% to the score, and the project 70%. Consequently, having all tasks (optional included), but only the minimum for the project, is good enough for a B. The miniproject can do an A by itself, has proven to go beyond the minimum, understood the theory, and applied it to the project. Having both: some of the optionals and expanding on the mini-project will help reach grade A. 
