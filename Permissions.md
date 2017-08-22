## User Stories

1. Alice signs up at PursuanceProject.org, creates a pursuance, then invites Bob to join.  She decides to make Bob an **Admin** once he has joined.  Bob can do anything Alice can do except kick high-ranking users out of Alice's pursuance, and Alice can always demote Bob if she sees fit.

2. Bob invites Cassie as a **Regular User**.  Cassie cannot invite other people to join, but she can create tasks(???), be assigned tasks, and participate in discussions.

3. Bob then invites David, who is less trusted, and so David is a **Restricted User**.  He can only see, work on, and discuss tasks to which he has been assigned.

4. Alice then invites Eva, a close friend, then makes her a **Super User**.  Eva can invite other people, and archive and assign tasks, but cannot nuke (permanently delete) tasks.


## Fine-grained permissions

Below is a table indicating which roles have which default permissions within a pursuance.

- `X` indicates that the given role has the given permission for all tasks by default
  - Excludes tasks with special permissions (e.g., tasks that only Admins and up can view)
- `(X)` indicates that the given role has the given permission _for some tasks but not all_


| Role | View task | Discuss task | Suggest (sub)tasks | Suggest banning user | (Re)Assign task | Invite |(Un)Ban user |  Create (sub)tasks | Edit task | Archive task | Nuke task | Set special task permissions | Set user roles | Nuke pursuance |
| ---        | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| God/Primary  |  X  |  X  |  X    |  X  |  X  |  X  |  X  |  X  |  X  |  X  |  X  |  X  |  X  |  X  |
| Admin        |  X  |  X  |  X    |  X  |  X  |  X  |  X  |  X  |  X  |  X  |  X  |  X  |  X  |     |
| Asst Admin   |  X  |  X  |  X    |  X  |  X  |  X  |  X  |  X  |  X  |  X  |     |     |     |     |
| Recruiter    |  X  |  X  |  X    |  X  |  X  |  X  |     |     |     |     |     |     |     |     |
| Assigner     |  X  |  X  |  X    |  X  |  X  |     |     |     |     |     |     |     |     |     |
| Change Agent |  X  |  X  |  X    |     |     |     |     |     |     |     |     |     |     |     |
| Seedling     | (X) | (X) | (X)   |     |     |     |     |     |     |     |     |     |     |     |

### Advanced permissions

Ideas:

- Edit tasks created by you
  - (EDIT: This needs to be there from the beginning, so I just added a `tasks.created_by` column so that we can enable all users to modify tasks they've created)
- Subscribe to another user's activity
- Give someone else the ability to subscribe to other users' activity
- Enable certain users to perform certain actions (e.g., ban a user) that they can't do by themselves _but only if a certain number of other users with a certain roles agrees with them_
  - If we get good at doing this sort of thing in general, then we can thereby enable the creation of democratic pursuances that allow for the majority of users (with > 25 karma points?) to vote/determine what happens in those pursuances