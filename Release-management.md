
## 1.1 The software is released to the end user
![Schermafbeelding 2025-01-18 153519](https://github.com/user-attachments/assets/054f8129-f1b8-4b57-bfe1-a340d29b7f8d)

## 1.2 Every release is based on well formatted user stories
Due to the amount of user stories, we found it better practice to add these on a separate page. 
You can find a list of our user stories here: [User Stories Page](https://github.com/HZ-HBOICT-Y2-2425/uvc-project-frontend-team-5-taste-the-change/wiki/Our-User-Stories).

_To see an example of user stories being mentioned in a release, please refer to 1.1_

## 1.3 A sprint planning is being held, and a sprint planning is being made
![Schermafbeelding 2025-01-18 160730](https://github.com/user-attachments/assets/0fd5d8f1-6a41-4ec0-a503-a7daaa072d87)
![Schermafbeelding 2025-01-18 160221](https://github.com/user-attachments/assets/aab474b7-4652-4d1e-8911-0995c5c8619d)

It is a bit hard to read, but this shows an example of our sprint planning, which is two weeks. You can also view the sprint planning for sprint 2 (which is in the example) here: [Taste the Change - Sprint 2](https://github.com/orgs/HZ-HBOICT-Y2-2425/projects/37/views/2)

## 1.4 The new software is smoke tested
_Refer to the [github Actions](https://github.com/HZ-HBOICT-Y2-2425/uvc-project-frontend-team-5-taste-the-change/actions), [deployment pipeline](https://github.com/HZ-HBOICT-Y2-2425/uvc-project-frontend-team-5-taste-the-change/wiki/Deployment-Pipeline) and [testing](https://github.com/HZ-HBOICT-Y2-2425/uvc-project-frontend-team-5-taste-the-change/wiki/Testing) sections._

## 2.1 A feature release has been realised
_Please refer to 1.1_

## 2.2 An overview exists of all released user stories (and in which release)
![Schermafbeelding 2025-01-18 160908](https://github.com/user-attachments/assets/b6b06786-193f-4bc9-a968-4cb763cdd021)

In the figure above you can see a column of our planning (each sprint has this column) which shows which user stories were completed this sprint. 

## 2.3 The backlog contains all the items for a available development days per sprint * n sprints * m developers.
![Schermafbeelding 2025-01-18 161314](https://github.com/user-attachments/assets/403332f9-5705-48c2-911d-9d9025ef6f2f)

_Please refer to the user stories ([User stories page](https://github.com/HZ-HBOICT-Y2-2425/uvc-project-frontend-team-5-taste-the-change/wiki/Our-User-Stories)) to see the calculation for our team, which is at the bottom of the page._

## 2.4 The new software is tested locally (system test)
With the use of [pull requests and reviews](https://github.com/HZ-HBOICT-Y2-2425/uvc-project-frontend-team-5-taste-the-change/pulls?page=1&q=is%3Apr+is%3Aclosed) on locked branches (main and development), each developer (or assigned reviewer) has to test a feature on their end before merging it.
![image](https://github.com/user-attachments/assets/9105610f-ef7c-4fe8-92b2-3bbad297e76e)

## 2.5 A release has been rolled back to an earlier stable version
Release 2.0 has had to be deleted when it was first created due to missing the updated footer. We temporarily rolled back to version 1.0 while updating the last bits of code before remaking the 2.0 release.

## 2.6 A hotfix release has been realised
We have hotfixed the recipe page's alignment with the following pull request:
![image](https://github.com/user-attachments/assets/34c570d9-b3dc-425c-9fdb-7c24fafdec48)

## 2.7 Project documentation is updated for every release (to support onboarding of a new developer/tester)
Refer to the [github project](https://github.com/orgs/HZ-HBOICT-Y2-2425/projects/37/views/4) sprints, where at the end of each we take note of the release creation and everything that was done and what still needs to be done.
![image](https://github.com/user-attachments/assets/ef1970ad-e464-44f2-a5f8-85c9b31ae27c)

## 2.8 The new software is tested with the end user (acceptance test)
Each sprint, we had 3 user tests which you can find more about in the sprint reports like the screenshot below. We organised all feedback from users into starts stops and keeps and then collectively discussed the priority and feasibility of each.

![image](https://github.com/user-attachments/assets/f948e448-0df0-4245-bd1c-154460413d49)

## 3.1 A (release schedule) planning is made for the long run, co-ordinated with the end user and developers
The current schedule is to have all features merged into development, at most, by friday morning (last day of each sprint), merge development into main, and friday afternoon create a release off of main with all the completed user stories as description.