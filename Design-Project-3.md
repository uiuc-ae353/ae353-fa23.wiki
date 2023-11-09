
## Design Project \#3 (Drone)

### System 

The fourth project that you will complete this semester is to design, implement, and test a controller that enables a quadrotor - aka "the drone" - to race through rings from start to finish without crashing:

<p align="center">
<img width="789" alt="image" src="https://github.com/uiuc-ae353/ae353-fa23/assets/143026883/d48c4015-abfa-4d90-8828-4ec10e19ed61">
</p>

In particular, your drone will be racing with other drones. You will need to take care not to run into these other drones, as collisions may cause drones to crash.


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
* DroneDemo.ipynb – A Jupyter notebook that provides a demo of the interface to the drone simulator and a template to help you get started. It also provides comments on what you should do in the code and at the very end provides code to test multiple drones (which is needed only for the bonus contest).
* ae353_drone.py – A Python script that provides an interface to pybullet simulator. This is imported in the Jupyter notebook as shown in DroneDemo.ipynb. **Do not modify** this file
* urdf – A folder containing files needed for the simulator. You don’t need to modify
any of the files in this subfolder for the project
* my_image.png – The image used on the drone when you run the simulator. You can
replace it with any other .png image.
* students – You need this folder and the files in it only if you are participating
in collision avoidance contest. If you want to test multiple controllers, you have
to place the following two files for each controller in the students subfolder:
  * template.py – provides a sample code of stand-alone Python controller file. You
should create such a Python file to participate in the contest, i.e., all your code
for controller design should be inside the RobotController class of the Python
file. You can copy A, B, and C matrix values directly and use it in this file.
  * template.png – the image that will show up on the top of the drone running
template.py controller. For each controller Python file you place in this folder
for testing, you have to place one such image file.

Again, you need a .py file and a .png file for each drone/controller you want to test (for the
contest). ae353_drone.py and the files in the urdf subfolder are needed for the simulator
to run and hence should always be in the same folder as the one in which the notebook you
are working on is. However, you do not have to directly access or modify any of these files
for this project.

### Tasks
First, you must do **all** of the following things:
* Linearize the equations of motion and a sensor model (the sensor model is straightforward,
ask in Canvas if you have questions). Verify that the equilibrium point you
picked is indeed an equilibrium point.
* Show that the linearized system is both controllable and observable.
* Design a stable controller and a stable observer.
* Add trajectory tracking to enable movement between rings. This could be something
as simple as switching the equilibrium point to the latest target ring center. However,
you could always come up with better ways to do this – gradually changing your target
point to the center of next target ring is one particular option.
* Implement the controller and observer and test them in simulation.
* Access the stored data from the simulation and create at least one plot that shows
interesting features – it could be your trajectory from origin to target. Code for sample
plots is provided in the DroneDemo.ipynb notebook.

### Bonus Questions
Once you have a working control design, you can turn your attention to the following additional
analysis and competition for bonus points:
* Designing a controller that can reach the last ring through 5 or more rings – you should
submit working code for verification and also mention this addition work in the report
under a title “Bonus Work”. (up to 5 bonus points)
* Designing a controller that can reach the final ring while avoiding collision with other
drones flying in the same arena. (up to 10 bonus points)
  * You will have to simulate four copies of your own controller in drones starting
at different initial points. You will have to describe your strategy for avoiding
collisions between drones and show relevant results in the report. All the drones
should reach the final ring – passing through all the rings – to get bonus points.
  * Sample code for running multiple stand-alone controllers from their corresponding
.py files in the same simulator is provided at the end of DroneDemo.ipynb
notebook.
* (Contest - see Section 4 for details) Designing a controller that reaches the final ring
as quickly as possible. You will receive bonus points inversely proportional to the
time your drone takes, i.e., the fastest drone gets 10 points and then rest get a score
depending on how close their timing is to the best timing. (up to 10 bonus points)

### Deliverables
We will use Canvas for submitting design projects and Google forms for entry into the
competition. You must create a compressed folder (.zip) titled DP3-submission with the
code and the report in the format described below and submit by 11:59PM CST on December
6.

For entry into the competition, submit your stand alone controller Python file with the
name “net_id.py” and also submit an image named “net_id.png” in the form at this link.
You may have to login with your Illinois email to access the form. You should submit your
code in the form by 6:00 PM, December 4, to participate in the contest.

#### Code
This code will satisfy the following requirements:
* It must be in a folder called code (lower case).
* It must include a single notebook called GenerateResults.ipynb that could be used
to reproduce all of the results that you show in the report.
* It must include all the other files (with the right folder structure) that are necessary
for GenerateResults.ipynb to function.
* It must not rely on any dependencies other than those associated with the conda
environment described by ae353-bullet.yml.
* **Do NOT** submit any of the competition related files here - they must only be submitted
through the Google form.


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

#### Submission Instructions (for code and report) 
To make it easier logistically, there will be *two* assigned submissions for this project on Canvas. Please submit the following *separately*:
* Report: Submit a pdf version of your report
* Code: Compress your code into a zip file and submit the zip file. 

### Contest
There will be an opportunity to race with your friends in a friendly contest on December
4. To participate, you must submit your code in Google form by 6:00 PM, 4th
December. The same project code that you are using for the purpose of control design and
simulation will be used to run race in this contest.

#### Minimizing Time to Rings
* The goal in this competition is to minimize the time your drone takes to reach the last
ring. We will fly each submission individually in the same arena, record the timings if
the drone is successful in reaching the last state, and give bonus points based on that.
* The arena may have 2 or more number of rings; the number of rings will be decided
later depending on the performance of the submitted controllers.
* To enter the contest, you will have to package all of your code into a stand-alone
Python file. You can look at the template.py file inside the students subfolder of the
code for a template of the Python file inside the RobotController class. You can copy
your A, B, C matrix values into this Python file if you want to instead of rewriting all
the linearization code in the Python file.
* You should submit the Python file along with an image to enter the contest. This
image will be used to distinguish your drone from others in the simulation. A link to
the form to enter the contest can be found in Section 3.

### Evaluation
Your work will be evaluated based on completion of the tasks and the resulting description
of the results, on submission of working code, and your report being formatted correctly.
Late submission will be penalized (by up to 25% for the first week of delay—prorated for
the actual amount of delay—and 50% after then). You can receive upto 20% bonus points
by attempting the bonus questions and contests as described in Section 2.1.
