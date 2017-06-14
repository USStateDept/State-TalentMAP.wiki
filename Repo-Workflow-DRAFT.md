This page is meant to help define the workflow process the core team uses. Check out our [ZenHub Board](https://github.com/18F/web-design-standards/graphs/contributors#boards?notFullScreen=false&repos=35968578,37684909,64315743) to see our current workflow status and what we are currently working on across all 3 repos. 

For more information about our labeling system, head on over to our [label glossary](https://github.com/18F/web-design-standards/wiki/Label-glossary).

## Component Maturity Lifecycle
Components of the draft web design standards have a defined maturity lifecycle that lives outside, but is related to, the workflow of issues and pull requests. You can find the maturity lifecycle here - https://github.com/18F/web-design-standards/wiki/Component-Maturity-Scale. This maturity model is meant to describe how a component goes from inception through becoming an official component of the draft web design standards. 

## Issues
The table below outlines the steps and processes the core team takes when reviewing issues that have been submitted to the repo.

<table>
  <thead>
    <tr>
      <th scope="col" align="left">Phase</th>
      <th scope="col" align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row" align="left">Backlog</th>
      <td>
        <ul>
          <li>Add Status</li>
          <li>Add Type[s]</li>
          <li>Add Skill[s]</li>
          <li>Add Priority</li>
        </ul>
      </td>
    </tr>
    <tr>
      <th scope="row" align="left">In Progress</th>
      <td>
        <ul>
          <li>Add to a Milestone </li>
          <li>Add assignee; whomever is working on a solve for this issue. This could easily be a contributor who has submitted a pull request that solves to the issue.</li>
          <li>Move to “In progress” in ZenHub</li>
        </ul>
      </td>
    </tr>
    <tr>
      <th scope="row" align="left">Review/QA</th>
      <td>
        <li>Pull request has been merged</li>
        <li>Test on staging site</li>
        <li>Move to “Done” in Zenhub</li>
      </td>
    </tr>
    <tr>
    <tr>
      <th scope="row" align="left">Done</th>
      <td>Code has passed all automated tests, manual checks and content reviews from core team members. It has also been reviewed on staging for browser and device testing. Issue is closed.</td>
    </tr>
  </tbody>
</table>

## Pull requests
We use the new "review" feature in Github to track the workflow of Pull Requests now. [For more information about our process, please read the contributing guidelines.](https://github.com/18F/web-design-standards/blob/staging/CONTRIBUTING.md)