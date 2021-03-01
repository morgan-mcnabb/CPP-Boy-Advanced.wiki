# Creating Issues
New issues should be contributed as follows:
* Name:
    1. Label spikes with 'SPIKE -' prepended.
    2. Provide a descriptive, concise name.
* Description:
    1. Make it clear which entity is benefiting from the issue. eg. "the team," "the user," "the CPU."
    2. Describe what should be accomplished upon completion.
* Tags:
    1. Assign the team member you believe is suited for the job.
    2. Assign appropriate Milestones and Projects
# Code Contributions
Code contributions should adhere to these guidelines:
* Create a new branch for your changes.
    * Branch names should follow this format: ```###-quick-desc```
    * With ```###``` being the issue number and ```quick-desc``` being a quick description of the issue, typically its name.
* Newly added code should utilize ```snake_casing```
* Add a descriptive commit message.
    * Eg. ```Added subprocess to make the adder() function more efficient```
    * Should refer to changes in past tense.
* Create a pull request to merge changes.
    * Pull requests should have a title referring to the issue resolved.
        * eg. ```Created a wiki #000```
    * Descriptions should give a brief description of the work done to achieve the goal, and include ```closes #[issue]```
    * Each pull request should be reviewed by a peer.