## 1.1 Pull-requests are used to add new software to the main repository
![Schermafbeelding 2025-01-18 150429](https://github.com/user-attachments/assets/69d1cb7c-dd51-404e-95a0-b4d7d0de1a21)
![Schermafbeelding 2025-01-18 150602](https://github.com/user-attachments/assets/ac1df808-4163-4f8f-836f-fd073f3d3f82)

## 2.1 A branching model exists that supports collaboration between team members
We have chosen to use the GitFlow model with a small modification. Instead of having a dedicated release branch, each merge from development into main will act as a new release. In the first figure you can see the classic GitFlow model and in the second figure you can see your adaptation of it. 

![gitflow-branching-strategy](https://github.com/user-attachments/assets/dc8c5c1b-4eb1-4d0e-98dd-3ddc1603feb5)
![UVC Project Diagrammen - Pagina 3](https://github.com/user-attachments/assets/664ff99e-674f-4aae-81b8-a39940052ad4)

## 2.2 The branching model supports multiple feature development
![Schermafbeelding 2025-01-18 152932](https://github.com/user-attachments/assets/a1a65dbf-14b7-46ae-9440-7b6dc48aa01e)
![Schermafbeelding 2025-01-18 153325](https://github.com/user-attachments/assets/68087282-ca8c-4565-a073-e8ec046e5e1e)

GitFlow facilitates multi-feature development by:
- **Isolation of features**: By having separate feature branches, each feature is developed in a place isolated from other features. This reduces the changes of conflicts, which in turn will better streamline and fasten our development process. 
- **Parallel Development**: Due to having separate feature branches, as a team we can work on multiple features at the exact same time, without being dependent on eachother. 
- **Integration and testing**: Feature branches will be merged into the development branch, which therefor serves as an integration branch. It enables Continuous Integration and testing of all features before merging it to main, ensuring no bugs are left behind. 

GitFlow's structured approach to branching helps manage complex projects, ensures code stability and allows for organized, efficient development of multiple features.

_For further proof, please refer to 2.1, Figure 2._

## 2.3 The branching model supports multiple releases
[Link to our releases](https://github.com/HZ-HBOICT-Y2-2425/uvc-project-frontend-team-5-taste-the-change/releases)
![Schermafbeelding 2025-01-18 153519](https://github.com/user-attachments/assets/ae50c7cc-32b5-47b4-8ae4-7b9ec1debab6)

GitFlow facilitates multiple releases by:
- **Parallel releases**: GitFlow supports the management of multiple release versions simultaneously. For example, while working on a major upcoming release, you can still maintain and patch the current release version without interfering with ongoing development using Hotfix branches.
- **Release stability**: The use of the main branch for releases ensures that only thoroughly tested and stable code is released. This reduces the risk of releasing unfinished or unstable features. 

By maintaining a well-defined branching strategy, GitFlow ensures that your codebase remains stable, organized and manageable, even as you handle multiple releases. 

## 2.4 The branching model supports a hotfix scenario (on released software)
![Schermafbeelding 2025-01-18 153627](https://github.com/user-attachments/assets/3c39c9dd-0e99-437d-870e-7efe5b923bd9)

GitFlow facilitates hotfices on released software by:
- **Hotfix branch creation**: When a critical bug is found in released code, a hotfix branch is created directly from the main branch. This allows us to isolate the bugfix from other ongoing development. This also ensures that urgent fixes can be addressed without waiting for the next release.
- **Direct deployment**: Once the hotfix is tested and confirmed, it can be merged back into the main branch and deployed immediately. This ensures that the fix reaches users as quickly as possible.
- **Synchronization**: After the hotfix is merged into main, it is also merged back into the develop branch to keep the development branch up-to-date, preventing the bug from reoccurring in future releases. 

By supporting hotfixes in this way, the GitFlow model allows for a structured yet flexible approach to managing urgent bug fixes, ensuring that critical issues can be resolved in a proper way and quickly reach the end user. 

## 3.1 Other branching models/workflows are useful as well but did not fit the teams way of working (elaborate the differences)
We made the decision to stick with a slightly adjusted version of GitFlow, as we felt that this branching model fit our way of working best, while also supporting our needs regarding managing multiple releases, developing multiple features simultaneously & creating hotfixes on released software. 

### Pros of GitFlow
- Allows parallel development to protect the production code so the main branch remains table for release while we can continue developing features on separate branches. 
- It is easier to organize our work. The branch model is straightforward and it is clear to everyone which purpose each branch serves. This way we can quickly find the branch we need & avoid mix-ups. 
- It is the ideal model for handling multiple versions of production code. 

### Cons of GitFlow
- In the event that testing of changes fails, it will become difficult to find out where the issue exactly is, due to the big amount of commits. 
- Can be complicated and advanced for many of today's projects. 
 
### Some of the other options that we looked at are:

***

### GitHub Flow
This is a simplified version of GitFlow, where both the release and development branches have been removed. You make feature branches off of main and when you finish developing and testing you merge that back into main. The feature branch is then deleted. Some pros and cons about this model:
- **pro**: Suited for small teams and web applications. 
- **pro**: Allows for fast feedback loops so teams can quickly identify issues and resolve them.
- **con**: Not suitable for handling multiple releases.
- **con**: The lack of development branches makes this strategy vulnerable to bugs, which could lead to unstable production code.

### GitLab Flow
GitLab Flow is a simpler alternative to GitFlow that combines feature-driven development and feature branching with issue tracking. GitLab Flow works directly from the main branch, so there is no development branch involved. This is great when you prefer to have your staging environment & production environment separately. Since this model didn't fit us at all, here's a few reasons why:
1. Separate staging & production environments
2. Not suitable for continuous integration (due to separate environments)
3. Works best of situations where you don't control the timing of the release, such as when a new version first has to be reviewed and approved by an external party, before it actually releases to the end user.

### Trunk-based development
Trunk-based development is a branching strategy that requires no branches. Instead, developers integrate their changes into a shared trunk at least once a day. This shared trunk should be ready for release anytime. The idea behind this is that you can make smaller changes more frequently and avoid merge conflicts. Some pros and cons of this model are:
- **pro**: Fits continuous integration
- **pro**: Allows you to have better visibility over what changes are being made
- **con**: Very vulnerable to bugs sneaking in
- **con**: Is more suited for senior developers, who already have quite a lot of experience with different models for development and like to experiment.
