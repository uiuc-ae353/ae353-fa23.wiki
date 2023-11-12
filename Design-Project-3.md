
## Design Project \#3 (Drone)

### System 

The fourth project that you will complete this semester is to design, implement, and test a controller that enables a quadrotor - aka "the drone" - to race through rings from start to finish without crashing:

<p align="center">
<img width="789" alt="image" src="https://github.com/uiuc-ae353/ae353-fa23/assets/143026883/d48c4015-abfa-4d90-8828-4ec10e19ed61">
</p>


### Context 

Imagine that, working as a control systems engineer, you have been hired by [Tiny Whoop](https://www.tinywhoop.com/) to design a controller for a small-scale drone. In particular, imagine that Tiny Whoop intends to market this drone to amateur pilots for racing (e.g., see their [alley cat coffee cup invitational race](https://youtu.be/jnXgoRxyVqU?t=283)). Your job is to show that this drone — with a suitable controller — is capable of high-speed, agile flight.

As you work on this project, we encourage you to think about other possible applications of drones such as these. [PowderBee](https://snowbrains.com/new-avalanche-rescue-drone-in-the-works/) from [Bluebird Mountain](https://www.springwise.com/innovation/sport-fitness/powderbee-drone-avalanche-rescue/), for example, is intended to find avalanche victims (i.e., people buried under thick snow) quickly so they can be rescued before succumbing to asphyxiation, hypothermia, or other injuries — every second counts in rescue applications, just as for racing drones.


### Model 


The motion of each drone is governed by ordinary differential equations with the following form:

<p align="center">
<img width="667" alt="image" src="https://github.com/uiuc-ae353/ae353-fa23/assets/143026883/4b66ec39-9eaf-45dc-8d75-d32fd50531e7">
</p>

In these equations:

* $p_x$ is the **$x$ position** (m)
* $p_y$ is the **$y$ position** (m)
* $p_z$ is the **$z$ position** (m)
* $\psi$ is the **yaw angle** (rad)
* $\theta$ is the **pitch angle** (rad)
* $\phi$ is the **roll angle** (rad)
* $v_x$ is the **linear velocity along the body-fixed $x$ axis** (m/s)
* $v_y$ is the **linear velocity along the body-fixed $y$ axis** (m/s)
* $v_z$ is the **linear velocity along the body-fixed $z$ axis** (m/s)
* $w_x$ is the **angular velocity about the body-fixed $x$ axis** (rad/s), which points forward
* $w_y$ is the **angular velocity about the body-fixed $y$ axis** (rad/s), which points left
* $w_z$ is the **angular velocity about the body-fixed $z$ axis** (rad/s), which points up
* $\tau_x$ is the **net torque about the body-fixed $x$ axis** ($N\cdot\text{m}$)
* $\tau_y$ is the **net torque about the body-fixed $y$ axis** ($N\cdot\text{m}$)
* $\tau_z$ is the **net torque about the body-fixed $z$ axis** ($N\cdot\text{m}$)
* $f_z$ is the **net force along the body-fixed $z$ axis** ($N$)

A symbolic description of these equations of motion(DeriveEOM-Template.ipynb) is provided with the project code.

The actuators that produce the net torques $\tau_x, \tau_y, \tau_z$ and net force $f_z$ are the four rotors on the drone, each of which is driven by an electric motor. These rotors can spin in only one direction, and have minimum and maximum speeds. These bounds limit the torques and forces that can actually be produced. These limits are more complicated than simple minimums and maximums. Here are two ways to get a sense for what these limits are:

* Call the function

  ```python
  (
    tau_x,
    tau_y,
    tau_z,
    f_z,
  ) = simulator.enforce_motor_limits(
    tau_x_cmd,
    tau_y_cmd,
    tau_z_cmd,
    f_z_cmd,
  )
  ```
  to find the torques and forces that would actually be applied for given torque and force commands. Note that this function cannot be called from within your controller code — it can only be called from elsewhere in your notebook, for the purpose of testing.

* Use your data from simulation to plot both the torque and force commands as well as the torques and forces that are actually applied. An example is provided in the template notebook.

Ask if you want more details about the mapping from commanded to actual forces and torques.

Sensors provide a noisy measurement of the position in space of two markers (`pos_markers`), one at the center of the front rotor and one at the center of the rear rotor. This is the sort of measurement that would be provided by a standard commercial motion capture system (e.g., [OptiTrak](https://optitrack.com) or [Vicon](https://www.vicon.com)). A symbolic description of sensor model(DeriveEOM-Template.ipynb) is provided with the project code.

In addition to these marker position measurements, your controller is also provided with the following information:

* the position (`pos_ring`) of the center of the next ring that the drone needs to pass through
* the vector (`dir_ring`) normal to this next ring (i.e., pointing through its center)
* a flag (`is_last_ring`) that indicates if this next ring is the last ring, a.k.a., the "finish"
* the position (`pos_others`) of all other drones.

The code provided simulates the motion of this system (DroneDemo-Template.ipynb) and also derives the dynamic model and sensor model in symbolic form (DeriveEOM-Template.ipynb).

The goal is to race as fast as possible from the start ring to the goal ring, passing through all the rings in between.

### Provided Files:
* DeriveEOM.ipynb – A Jupyter notebook that provides the derivation of equations of motion for the drone
* DroneDemo.ipynb – A Jupyter notebook that provides a demo of the interface to the drone simulator and a template to help you get started. It also provides comments on what you should do in the code and at the very end provides code to test multiple drones (which is needed only if you are racing against your friends).
* ae353_drone.py – A Python script that provides an interface to pybullet simulator. This is imported in the Jupyter notebook as shown in DroneDemo.ipynb. **Do not modify** this file
* urdf – A folder containing files needed for the simulator. You don’t need to modify
any of the files in this subfolder for the project
* my_image.png – The image used on the drone when you run the simulator. You can
replace it with any other .png image.
* students – You need this folder and the files in it only if you would like to race with your classmates. If you want to test multiple controllers, you have
to place the following two files for each controller in the students subfolder:
  * template.py – provides a sample code of stand-alone Python controller file. (You
should create such a Python file to race against your friends, i.e., all your code
for controller design should be inside the RobotController class of the Python
file. You can copy A, B, and C matrix values directly and use it in this file).
  * template.png – the image that will show up on the top of the drone running
template.py controller. For each controller Python file you place in this folder
for testing, you have to place one such image file.

Again, you need a .py file and a .png file for each drone/controller you want to test. ae353_drone.py and the files in the urdf subfolder are needed for the simulator
to run and hence should always be in the same folder as the one in which the notebook you
are working on is. However, you do not have to directly access or modify any of these files
for this project.

### Tasks
First, you must do **all** of the following things:
* Linearize the equations of motion and a sensor model (the sensor model is straightforward,
ask in Canvas if you have questions). Verify that the equilibrium point you
picked is indeed an equilibrium point.
* Show that the linearized system is both controllable and observable.
* Design a stable controller and a stable observer with respect to the linearized system.
* Add trajectory tracking to enable movement between rings. This could be something
as simple as switching the equilibrium point to the latest target ring center. However,
you could always come up with better ways to do this – gradually changing your target
point to the center of next target ring is one particular option.
* Implement the controller and observer and test them in simulation.
* Access the stored data from the simulation and create at least one plot that shows
 your trajectory from origin to target -- your plot should also have the the rings that it passed through (these rings can be very simple 3 dimensional torus). Code for sample plots is provided in the DroneDemo.ipynb notebook. **You are also required to submit a video showing your drone moving from the initial position to the final goal ring.** 
* Your report must contain a section (in words) about how the controller was designed -- make sure to include all relevant mathematical formulations. 

### Bonus Questions
#### Bonus 1: Early submission:
**If you submit all your deliverables 2 days before the deadline (i.e. by 12/01/2023, 11:59PM), you will be given a full 7% bonus credit.**
*Please note:* If you choose to submit before time, please do not submit a second time after Friday -- if you choose to, please email the TA (gokulp2@illinois.edu) or else, only your first submission will be marked.


 #### Bonus 2: Minimizing Time to Rings 
Once you have a working control design, you can turn your attention to the following additional
analysis for bonus points:
* Designing a controller that can reach the last ring through 5 or more rings – you should
submit working code for verification and also mention this addition work in the report
under a title “Bonus Work”. (up to 5 bonus points)
* Designing a controller that can reach the final ring while avoiding collision with the rings in the arena. (up to 10 bonus points)
    * You will have to describe your strategy for avoiding
collisions between the drone and the rings and also show relevant results in the report. The drone
should reach the final ring – passing through all the rings – to get bonus points.
* The goal in this project is to minimize the time your drone takes to reach the last
ring. Please record the timings if the drone is successful in reaching the last state, and include them in your report.




### Deliverables
We will use Canvas for submitting design projects and the video file. You must create a compressed folder (.zip) titled DP3-submission with the
code and the report in the format described below and submit by 11:59PM CST on December
3 (early submission bonus by 11:59 PM, December 1).


#### Code:
This code will satisfy the following requirements:
* It must be in a folder called code (lower case).
* It must include a single notebook called GenerateResults.ipynb that could be used
to reproduce all of the results that you show in the report.
* It must include all the other files (with the right folder structure) that are necessary
for GenerateResults.ipynb to function.
* It must not rely on any dependencies other than those associated with the conda
environment described by ae353-bullet.yml.

#### Report:
* It must be a single PDF document that conforms to the guidelines for [Preparation of Papers for AIAA Technical Conferences](https://www.aiaa.org/events-learning/events/Technical-Presenter-Resources). In particular, you **must** use either the [Word](https://www.aiaa.org/docs/default-source/uploadedfiles/aiaa-forums-shared-universal-content/preparation-of-papers-for-technical-conferences.docx?sfvrsn=e9a97512_10) or [LaTeX](https://www.overleaf.com/latex/templates/latex-template-for-the-preparation-of-papers-for-aiaa-technical-conferences/rsssbwthkptn#.WbgUXMiGNPZ) manuscript template.
* It must have a descriptive title that begins with "DP3" (e.g., "DP3: <Title>").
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

#### Video:
* You are also required to submit a video showing your drone moving from the initial position to the final goal ring.
* There will be a separate Canvas submission section for video submission.
* You can record the video using a screenrecorder or use PyBullet's in-built video recorder, the code for the same is provided in the template file. 


#### Submission Instructions (for code and report) 
To make it easier logistically, there will be *three* assigned submissions for this project on Canvas. Please submit the following *separately*:
* Report: Submit a pdf version of your report
* Code: Compress your code into a zip file and submit the zip file. 
* Video: Submit your video as a .mp4 file. 


### Evaluation
Your work will be evaluated based on completion of the tasks and the resulting description
of the results, on submission of working code, video and your report being formatted correctly.

*Please note:* You will be allowed only *one* late submission for this project.


### Frequently asked questions


##### How do I get started?

The first thing you should do is update your local copy of the repository with the DesignProblem02 file, to do this, please follow the [installation instructions](https://github.com/uiuc-ae353/ae353-fa23/wiki/Installation-instructions), very specifically, follow the 'Do this every time' section and run the command 
```
git pull
```
This will update your local copy of the repository with the code for Design Problem 02. Verify that you can run the simulation, and mess around a little bit with different actuator commands (e.g., constant wheel torques) to get a sense for how the system responds.

After that, if you have read the entire project description and are not sure how to proceed, then take your best guess and ask a question on Canvas. Improving your ability to get unstuck by asking a good question is an explicit goal of this course.


