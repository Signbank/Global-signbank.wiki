How
---
If you have the required permissions, you can deploy the Global and VGT installations of Signbank from here on Github, by going to 'Actions' > 'Deploy' > 'Run workflow' > 'Run workflow'

<img width="500" alt="image" src="https://github.com/user-attachments/assets/656d838a-9d70-45ab-ab47-addf622bfbd5" />

What happens under the hood
----------------------------
Clicking 'Run workflow' will cause Github to contact [self hosted runners](https://docs.github.com/en/actions/concepts/runners/self-hosted-runners) on both instances, which will use [the deploy action](https://github.com/Signbank/Global-signbank/blob/master/.github/workflows/deploy.yml) to run Signbank's [deploy script](https://github.com/Signbank/Global-signbank/blob/master/deploy.sh).

Future
------
Ideally, in a later stage:
* This deploy will automatically follow merging pull requests into the main branch
* We will also see the results of the unit tests