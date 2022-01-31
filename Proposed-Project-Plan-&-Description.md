# Proposed Project Plan/Syllabus

## Introduction:
This document will serve as a working document for the proposed project plan/syllabus for ME 391: Independent Study. This document serves to document the proposed goals for Matt Post (ME’22) for this course. Matt and Professor Brown have identified the need of a high level lap time simulator for Lafayette Motorsports Endeavor, which will be the focus of Matt’s independent study.

## Project Description:

This project is to develop a lap time simulation tool to be used for the Lafayette Motorsports project. The lap time simulation will allow for Lafayette Motorsports to input GPS data for a given track and relevant car parameters and have returned their projected lap time around the track for varying driver styles. The project is split into three tentative phases (w/an additional phase 0 for initial administrative work):

### Phase 0: Administrative Setup
Description: This phase serves as a primer for the first two week of the semester for any necessary administrative work. This phase should be completed as soon as possible in order to commence with the project. 
Validation Method: Not Applicable 

Tentative Completion Date(s): 2/1

###  Phase 1: Finish Point Mass Racer
Description: In ME 497: Senior Design I, Matt began work on a point mass simulation based on a homework assignment for Professor Brown’s ME 477: The need for speed course. This initial phase will encompass finishing the point mass simulation (PMS) and incorporating additional scripts written by Professor Brown (for steady speed cornering) and Harry Ma ME ‘22 (for engine dynamics). 
Validation Method: Validation will occur in CarSim in order to compare accuracy of simulation.

Tentative Completion Date(s): Construction: 2/21, Validation: TBD

### Phase 2: Develop Driver Models
Description: This phase will serve to develop driver models based on a literature review. These models will add additional complexity and more accurately predict the lap time of the car. Driver models will be developed based on a literature review of published vehicle dynamic and automotive journals. This phase serves as the end of the simulation/computational work on this project. At the completion of this phase Lafayette Motorsports will be able to run an Octave Jupyter notebook or MATLAB script to be able to determine the lap time of the car. 
Validation Method: Validation will occur in CarSim to compare simulation accuracy and driver model accuracy. 

Tentative Completion Date(s): Construction: 3/25, Validation: 4/1

### Phase 3: Convert to Web Application
Description: This phase will serve to incorporate the simulation in a java script web app. The web application will allow for a user to upload GPS data for a track and car parameters and have returned the car’s lap time, simulated acceleration, velocity, and other relevant parameters. Simulated data will be exportable as a text file for future access. Visually, the user of this application will be able to see an animation of their car going around their track and real time plots of selectable parameters of their car. An additional goal (but not full requirement) for this application will also be to allow for the user to establish multiple configurations of the car and see differences in car performance. (Ex: how does changing the roll stiffness impact lap time) Full metrics/constraints of the application are discussed in the metric and constraints document.
Validation Method: Case testing the application for varying configurations of car parameters and tracks.

Tentative Completion Date(s): Construction: 5/1, Validation: 5/8

## High Level Schedule & Relevant Action Items:
This section will be the more “working part of this document” where action items will be edited as the semester progresses. After each week’s meeting w/Professor Brown, Matt will update this section with any needed changes and action items for the week. These action items will also be represented in the project section of the Github repository in order to visually assess progress. Each week will be assigned a phase indicator as well. 

Week 1: Approval for project and Initial Scoping. (P0)

Action Items:

* Begin Scoping project
* Functionalize Harry’s code
* Project Plan Document

***

Week 2: Scope Additional Models for PM & Complete Admin Matters (P0/P1)

Action Items:

* Email Registrar/Talk to Sabatino about actually getting into ME 391
* Find GPS to text file application to construct simple “test track”
* Construct test track
* Straight, corner, straight on quad
* Set up Github Repo
* Learn Github Basics
* Up load initial documentation/start wiki
* Work on Point Mass Racer
* Identify why going to fast for simulation
* Try to incorporate engine model
* Read SS turning notebook 
* Synthesize notebook to a cheat sheet for personal comprehension (Milliken & Milliken may be a resource)
* Block diagram of how to functionalize notebook
* Scope additional models needed for PM Sim Talk w/Brown on 1/31
* Brake Model?
* Suspension?

***

Week 3: Functionalize SS Cornering / Begin Additional Model Construction (P1)

Action Items:

* Functionalize SS Cornering for PM
* Similar concept to what was done w/Harry’s code
* Begin Construction of Relevant Additional Models

***

Week 4: Finish Phase 1 Construction / Begin Validation (P1)

Action Items:

***
Week 5: Validation Phase 1 / Lit Review Phase 2 (P1/P2)

Action Items:

***
Week 6: Lit Review Phase 2 / Scope Phase 2 (P2)
Action Items:

***

Week 7: Model Construction [More specific after Lit Review/Scoping] (P2)

Action Items:

***

Week 8: Model Construction [More specific after Lit Review/Scoping] (P2)

Action Items:

***

Week 9: Spring Break / Documentation Update (P2)

Action Items:

***

Week 10: Finish Phase 2 Construction [More specific after Lit Review/Scoping] (P2)

Action Items:

***

Week 11: Validation Phase 2 / Javascript Beginnings / Scope Final product (P2/P3)

Action Items:

***

Week 12: Javascript tutorials / Begin Construction (P3)

Action Items:

***

Week 13: App Construction [More specific after Lit Review/Scoping]  (P3)

Action Items:

***

Week 14: App Construction [More specific after Lit Review/Scoping]  (P3)

Action Items:

***

Week 15: Phase 3 Validation / Complete Documentation [More specific after Lit Review/Scoping] (P3)

Action Items:

***