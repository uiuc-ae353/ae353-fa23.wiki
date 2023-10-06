## Design Project \#2 (Differential-drive robot in artificial gravity)

### System {#segbot-system}

The second project that you will complete this semester is to design, implement, and test a controller that enables a client — who is not an engineer — to steer a differential-drive robot quickly and safely around obstacles as it moves along the inside of a rotating space station under artificial gravity while avoiding hazards, as pictured below:

<p align="center">
<img width="356" alt="image" src="https://github.com/uiuc-ae353/ae353-fa23/assets/143026883/658ae0d4-42a7-4659-a54b-dc3de4d3b454"> <img width="353" alt="image" src="https://github.com/uiuc-ae353/ae353-fa23/assets/143026883/56d9f65f-7a3b-4557-90c0-74e04ed1fba5">
</p>

This robot consists of a *chassis* (dark blue), a *left wheel* (orange), and a *right wheel* (also orange). It is called "differential-drive" because two separate motors allow a different torque to be applied to the left wheel and the right wheel:

* If both wheels are rotating forward at the same rate, the robot moves straight.
* If the left wheel is rotating forward faster than the right wheel, the robot turns right.
* If the right wheel is rotating forward faster than the left wheel, the robot turns left.

The client will be given an interface that allows them to specify where on the station ring — farther to the left or farther to the right — they would like the robot to go (this desired position is indicated by a yellow sphere). The job of your controller is to get the robot there while keeping it balanced upright.


### Context {#segbot-context}

A differential-drive transmission is a common design choice for mobile robots. For example, NASA used it in a prototype of [Robonaut](https://robonaut.jsc.nasa.gov/R1/sub/mobility.asp). You can read more about the reasons why in the textbook [Introduction to Autonomous Mobile Robots, Second Edition (Siegward, Nourbakhsh, and Scaramuzza, 2011)](https://mitpress.mit.edu/books/introduction-autonomous-mobile-robots-second-edition), also [available online](https://ieeexplore.ieee.org/book/6267528) (for free from the [library at Illinois](https://ieeexplore-ieee-org.proxy2.library.illinois.edu/servlet/opac?bknumber=6267528) and at other academic institutions). The two-wheeled, differential-drive design has, of course, also been popularized by [Segway](https://www.segway.com/robotics/commercial/).

[Artificial gravity]((https://en.wikipedia.org/wiki/Artificial_gravity)) is one way to keep a mobile robot anchored to a space station. In particular, if the space station is rotation with angular velocity $\omega_\text{station}$ and if the radius of the station — the distance from the center of rotation to its inner surface — is $r_\text{station}$, then the robot will "feel" as if it were being pulled outward by gravity with acceleration equal to the centripetal accleration

$$ g = r_\text{station}\omega_\text{station}^2. $$

Artificial gravity is also one way to mitigate the health impacts of microgravity on human astronauts.  For example, astronauts lose more than 1% of mineral density in weight-bearing bones for each month they are in zero gravity (see [The Human Body in Space](https://www.nasa.gov/hrp/bodyinspace) for more information).

Many [assessments of artificial gravity in space missions](https://ntrs.nasa.gov/api/citations/20070023306/downloads/20070023306.pdf) have been performed by NASA and others, resulting in concepts like [Nautilus-X](https://en.wikipedia.org/wiki/Nautilus-X) or the [Voyager Space Station](https://orbitalassembly.com/), a "space hotel" pictured below that may begin construction as early as 2026:

<p align="center">
<img width="729" alt="image" src="https://github.com/uiuc-ae353/ae353-fa23/assets/143026883/ef1ae70a-44a2-4a08-aaf4-4b6f934b2765">
</p>

### Model {#segbot-model}

If we assume (incorrectly) that the inside of the space station is *flat* and not *curved upward*, then the motion of the system is governed by ordinary differential equations with the following form (see [Studies of Systems with Nonholonomic Constraints: the Segway and the Chaplygin Sleigh (Tuttle, 2014)](https://docs.lib.purdue.edu/open_access_theses/386) for a derivation):

<img width="357" alt="Screenshot 2023-10-06 at 9 34 29 AM" src="https://github.com/uiuc-ae353/ae353-fa23/assets/143026883/915d4944-f4bc-49f1-9988-a125764ac32b">

The details of the function $f$ get a little complicated:

<p align="center">
<img width="496" alt="Screenshot 2023-10-06 at 9 37 04 AM" src="https://github.com/uiuc-ae353/ae353-fa23/assets/143026883/4f6d6cd5-df73-43c6-a71b-4d906b7d0612">
</p>

So, you are encouraged to use the symbolic description of these equations of motion (given in DeriveEOM-Template.ipynb) that is provided with the project code -- there is no need to transcribe them yourself.

In these equations:

* $e_\text{lateral}$ is the **lateral error** (m), or the distance from the center of the robot (more precisely, from the *wheel center*, or the point halfway between its two wheels) to a line that passes through the yellow sphere around the station ring -- if this quantity is positive, then the robot is too far to the left; if this quantity is negative, then the robot is too far to the right
* $e_\text{heading}$ is the **heading error** (rad), or the difference between the orientation of the robot and the direction of the station ring -- if this quantity is positive, then the robot is pointing to far to the left; if this quantity is negative, then the robot is pointing too far to the right
* $v$ is the **forward speed** (m/s) -- positive means the robot is moving forward
* $w$ is the **turning rate** (rad/s) -- positive means the robot is turning left
* $\theta$ is the **pitch angle** (rad) -- positive means the chassis is pitching forward
* $\dot{\theta}$ is the **pitch rate** (rad/s)
* $\tau_R$ is the **right wheel torque** ($N\cdot\text{m}$) applied by the chassis to the right wheel -- positive torque will cause this wheel to rotate forward
* $\tau_L$ is the **left wheel torque** ($N\cdot\text{m}$) applied by the chassis to the left wheel -- positive torque will cause this wheel to rotate forward

Sensors provide measurements of all these variables (although these sensors do *not* provide any information about the station ring --- the extent to which it is curving upward or the location of obstacles, for example). Actuators allow you to choose what torques will be applied, up to a maximum of $\pm 1\;\text{N}\cdot\text{m}$.

**The goal is to design a controller that enables a client who is not an engineer to steer the robot as fast as possible around the ring of the space station without causing it to fall off the edge or to hit any obstacles.**

The provided DesignProblem02 folder within the repository contains the starter code. The following is a brief description of the provided files:

* SegbotDemo.ipynb – A Jupyter notebook that provides a demo of the interface to the Segbot simulator and a template to help you get started
* DeriveEOM.ipynb – A Jupyter notebook that provides the derivation of equations of motion for the Segbot
* ae353_segbot.py – A Python script that provides an interface to pybullet simulator. This is imported in the Jupyter notebook as shown in SegbotDemo.ipynb. Do not modify this file
* urdf – A folder containing files needed for the simulator. You don’t need to modify any of the files in this subfolder for the project

`ae353_segbot.py` and the files in the `urdf subfolder` are needed for the simulator to run and hence should always be in the same folder as the one in which the notebook you are working on is. However, you do not have to directly access or modify any of these files for this project.



### Your tasks {#segbot-your-tasks}

In this project, we would like you to be more specific about what you mean by "success" and to provide quantitative evidence supporting the claim that you have (or have not) succeeded. People often think about this in terms of **requirements** and **verifications**.

#### What is a requirement?

A **requirement** is a property that the system you are designing must have in order to solve your problem (i.e., a thing that needs to get done). A good requirement is quantifiable---it involves a number that must be within a certain range in order to solve your design problem. A good requirement is also both relevant (it *must* be satisfied---it is not optional) and detailed (it can be read and understood by anyone). Here is an example of a requirement that says what needs to get done but that most engineers would consider unacceptable:

> The robot shall move along the ring.

This requirement is not detailed. One way to improve it would be to say what it means to move along the ring:

> The wheel center shall remain close to the centerline of the ring.

This requirement is not quantifiable. One way to improve it would be to say how close:

> The wheel center shall remain within $\pm 0.1~\text{meters}$ of the ring centerline.

Most engineers would argue that this requirement still needs improvement. How long must the wheel center remain close to the centerline of the ring? Is there an upper bound on the time it must take for the wheel center to get close to the centerline of the ring, assuming it starts somewhere else? Must this requirement be satisfied only if the station is spinning at its nominal rate, or must it be satisfied for any spin rate within certain bounds? Must this requirement be satisfied no matter what the initial conditions are? Or, are there particular operating conditions within which the requirement applies? How fast must the robot be moving along the ring? Must the robot remain upright and moving at all in order to satisfy this requirement, or can it fall over and remain still so long as its wheel center is near the centerline of the ring when it falls? These are examples of reasonable questions that might be asked by an engineer reviewing the requirement. Your task is to define *one* requirement---that is quantifiable, relevant, and detailed---that makes clear what the system you are designing must do in order for your goal to be achieved.


#### What is a verification?

A **verification** is a test that you will perform to make sure that the system you are designing meets a given requirement. A good verification is based on a measurement---it checks that a quantity is in the range specified by the requirement. A good verification also has a set of instructions for how to make the measurement (an experimental protocol) and for how to interpret the results (methods of data analysis and visualization that provide evidence the requirement has been met). Consider the requirement given above (which, as we have said, still needs improvement):

> The wheel center shall remain within $\pm 0.1~\text{meters}$ of the ring centerline.

Here is a verification of this requirement that most engineers would consider unacceptable:

> The system will be tested in simulation.

This verification is not based on a measurement. Here is a better version that *is* based on a measurement:

> The error between the wheel center and the ring centerline will be found in simulation.

This verification does not include a set of instructions for how to make the measurement or for how to interpret the results. Here is a better version that *does* include a set of instructions:

> PyBullet will be be used to simulate the robot. The data generated by this simulation will be imported into a Jupyter Notebook for analysis with Python. The lateral error --- the perpendicular distance between the wheel center and the ring centerline --- will be found at each time step. The maximum absolute value of lateral error over all time steps will be reported. If this maximum value is less than $0.1~\text{meters}$, the requirement is met.

Most engineers would argue that this verification still needs improvement. For example, does the simulation generate the same results every time, or is there variation? Just as you saw on your first design project, it seems reasonable to suspect that different initial conditions will produce different results. A reasonable engineer, then, would question whether or not the results of only *one* simulation would really show that the requirement is met. Many verifications also provide more than just a single number as evidence---for example, they might produce a figure (e.g., a plot of error as a function of time) or some other type of visualization. Your task is to define *one* verification for your requirement that has a measurement and a set of instructions for how to make the measurement and how to interpret the results.


#### Ambiguous language in requirements and verifications
Many words and phrases are ambiguous and either require strict definitions or should not be used. They can have more than one meaning depending on the reader and background. Be sure that all language in requirements and verifications is not ambiguous at all. Imagine you have no background knowledge in either this project or engineering. Your requirements and verifications should still be easily understandable. Below follows a brief, and incomplete, list of ambiguous words and phrases avoided by most engineers while writing requirements and verifications:

* converge
* final
* end
* means
* good
* complete
* sufficient
* varying
* error
* fulfilled
* original
* upper
* lower
* within
* be able to
* be capable of


#### What requirement and verification would be most relevant?

Remember that your goal is to enable a non-expert to steer the robot safely around the station while avoiding obstacles. Think about requirements and verifications in terms of your client's needs. What must be satisfied by your control system to enable safe steering?


#### Things you need to do {#to-do-segbot}

Please do the following things:

* Define a requirement and a verification.
* Linearize the equations of motion.
* Show that the linearized system is controllable.
* Design a stable controller -- explain your design process and show that the designed controller is asymptotically stable. The controller design must be an honest effort at achieving the goal of moving around the track as fast as possible.
* Implement this controller and test it in simulation.
* Follow the instructions you wrote to verify that your requirement is (or is not) satisfied –- clearly explain the steps involved in the report.

As always, remember that your controller is not expected to "work" in all cases and that you should try hard to establish limits of performance (i.e., to break your controller). At minimum, you should rigorously vary the initial conditions, as you did in your first design project.

Then, consider at least one of the following questions:
* Is there a difference between the trajectory that is predicted by your linear model and the one that results from the nonlinear simulation?
* How do the initial conditions affect the resulting motion?
* How fast is it possible to get the robot to move around the track without it falling off?
* How does performance (e.g., quantified by lateral error) vary with the choice of speed at which the robot tries to move?
* How much can the track be tilted (see ground_pitch in the code) and still have your controller work?
* Doesitmatteriftherobotstartsfromrestorstartsalreadymoving(seeinitial_speed in the code)?
* Is it possible to completely eliminate lateral error (for example), despite not knowing the shape of the track?

You are also welcome to consider a similar question that you come up with on your own. There are many ways to go beyond minimum requirements (how does the spin rate impact the performance of your controller? how fast is it possible to get the robot to move around the ring without it falling off, falling down, or hitting anything? how does performance vary with the choice of speed at which the robot tries to move?) — come talk to us if you want an extra challenge.


### Your deliverables {#segbot-your-deliverables}

We will use Canvas for submitting design projects. You must create a compressed folder (.zip) titled DP2-submission with the code and the report in the format described below and submit by :

##### Code:
This code will satisfy the following requirements:
* It must be in a folder called code (lower case).
* It must include a single notebook called GenerateResults.ipynb that could be used to reproduce all of the results that you show in the report.
* It must include all the other files (with the right folder structure) that are necessary for GenerateResults.ipynb to function.
* It must not rely on any dependencies other than those associated with the conda environment.

##### Report:
* It must be a single PDF document that conforms to the guidelines for [Preparation of Papers for AIAA Technical Conferences](https://www.aiaa.org/events-learning/events/Technical-Presenter-Resources). In particular, you **must** use either the [Word](https://www.aiaa.org/docs/default-source/uploadedfiles/aiaa-forums-shared-universal-content/preparation-of-papers-for-technical-conferences.docx?sfvrsn=e9a97512_10) or [LaTeX](https://www.overleaf.com/latex/templates/latex-template-for-the-preparation-of-papers-for-aiaa-technical-conferences/rsssbwthkptn#.WbgUXMiGNPZ) manuscript template.
* It must have a descriptive title that begins with "DP2" (e.g., "DP2: Control of a differential-drive robot in artificial gravity").
* It must have the author name and affiliations.
* It must tell a story that shows you have found and explored something that interests you. 
* You may organize your report however you like, but a natural structure might be to have these sections:
  * *Abstract.* Summarize your entire report in one short paragraph.
  * *Nomenclature.* List all symbols used in your report, with units.
  * *Introduction.* Prepare the reader to understand the rest of your report and how it fits within a broader context.
  * *Theory.* Derive a model and do control design.
  * *Experimental methods.* Describe the experiments you performed in simulation in enough detail that they could be understood and repeated by a colleague. At minimum, this section should clearly define your requirement and verification.
  * *Results and discussion.* Show the results of your experiments in simulation (e.g., with plots and tables) and discuss the extent to which they validate your control design - in particular, the extent to which they verify your requirement. As always, remember to [focus on establishing limits of performance](#segbot-your-tasks).
  * *Conclusion.* Summarize key conclusions and identify ways that others could improve or build upon your work.
  * *Acknowledgements.* Thank anyone outside your group with whom you discussed this project and clearly describe what you are thanking them for.
  * *References.* Cite any sources, including the work of your colleagues.
* It should preferably be about 5 pages in length — it will be hard to show off your work with anything shorter, and it will be hard to keep readers’ attention with anything longer.

Before compressing your files into a compressed zip file for submission, the project folder should look like this:

### Evaluation

Your work will be evaluated based on completion of the tasks and the resulting description of the results, on submission of working code, and your report being formatted correctly. Late submission will be penalized (by up to 25% for the first week of delay—prorated for the actual amount of delay—and 50% after then), but extraordinary efforts may receive extra commendation.

### Frequently asked questions


##### How do I get started?

The first thing you should do is update your local copy of the repository with the DesignProblem02 file, to do this, please follow the [installation instructions](https://github.com/uiuc-ae353/ae353-fa23/wiki/Installation-instructions), very specifically, follow the 'Do this every time' section and run the command 
```
git pull
```
This will update your local copy of the repository with the code for Design Problem 02. Verify that you can run the simulation, and mess around a little bit with different actuator commands (e.g., constant wheel torques) to get a sense for how the system responds.

After that, if you have read the entire project description and are not sure how to proceed, then take your best guess and ask a question on Canvas. Improving your ability to get unstuck by asking a good question is an explicit goal of this course.


