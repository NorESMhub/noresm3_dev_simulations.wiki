## Before starting work on new development

The NorESM repository includes [issues](https://github.com/NorESMhub/NorESM/issues) and [milestones](https://github.com/NorESMhub/NorESM/milestones) for planned upcoming NorESM tags. Corresponding issues and milestones may exist on component level as well, if something is planned for a specific NorESM tag. Check to see if your planned development is included in these issues and milestones.

NorESM tags are managed by a "tag team", consisting of Steve (atmosphere), Matvey (land), Tomas (ocean) and Alok (coupled system). Please ping or contact tag team members if you wish to discuss model development that should go into a `NorESM3_0_alphaXX` tag.

## Workflow for model development

1. Use https://github.com/NorESMhub/noresm3_dev_simulations/issues
2. Raise an issue. 
3. Tag people. 
4. Outline the case by explaining the development, including which code base is used, and which source mods if any, and where the history files are stored
5. Run relevant diagnostics and include link to diagnostics
6. Upload case directory to github (we need to include Steve's recipe)
7. If there are issues that occur in the run - please add them to the discussions page
8. Upcoming simulations can be discussed in the discussions as well to coordinate priorities

## Creating a new tag at component level or in the NorESM repository

1. Create an issue  for the planned tag
   - The title should begin with the name of the planned tag (e.g., noresm3_0_alphaXX or noresm3_0_betaXX).
   - The description box should include all the new features, tunings, input data sets, and externals updates that will be included in this tag.
   - Each external update description should include a link to the related issue in that component (i.e., a planned tag issue in that component's issues page)
   - link to projects "NorESM development" and "NorESM3.0 model development - tags"
   - create or link to relevant milestone
   - add label "code release" and indicate a start and end date for the development
   - After creating the issue, make sure the status is "To Do"
2. After introducing code changes, run the system regressions tests to ensure that things are working as expected.
3. Once all code changes have been included in the repository, it is time to tag the code version. Make sure to include the "annotated" option when tagging versions in the NorESMhub project. This feature is not well supported in gitHub, so it is advised to create the tag in a local copy of the repository and push the tag to gitHub.


