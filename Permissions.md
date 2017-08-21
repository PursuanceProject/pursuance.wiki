## User Stories

1. Alice signs up at PursuanceProject.org, creates a pursuance, then invites Bob to join.  She decides to make Bob an **Admin** once he has joined.  Bob can do anything Alice can do except kick high-ranking users out of Alice's pursuance, and Alice can always demote Bob if she sees fit.

2. Bob invites Cassie as a **Regular User**.  Cassie cannot invite other people to join, but she can create tasks(???), be assigned tasks, and participate in discussions.

3. Bob then invites David, who is less trusted, and so David is a **Restricted User**.  He can only see, work on, and discuss tasks to which he has been assigned.

4. Alice then invites Eva, a close friend, then makes her a **Super User**.  Eva can invite other people, and archive and assign tasks, but cannot nuke (permanently delete) tasks.


## Fine-grained permissions


| Role | Invite | Set roles | Set perms |  Create (sub)tasks | Edit | (Re)Assign | Discuss | View | Archive | Nuke |
| Role       | Inv | Set R | Set P | C | Edit | Assn | Disc | V | Arch | Nk  |
| ---        | --- | ---   | ---   | --- | --- | --- | --- | --- | --- | --- |
| God        | X   |  X    |  X    |  X  |  X  |  X  |  X  |  X  |  X  |  X  |
| Admin      | X   |  X    |  X    |  X  |  X  |  X  |  X  |  X  |  X  |  X  |
| Asst Admin | X   |       |       |  X  |  X  |  X  |  X  |  X  |  X  |  X  |
| Recruiter  | X   |       |       |     |     |     |  X  |  X  |     |     |
| Assigner   |     |       |       |     |     |  X  |  X  |  X  |     |     |
| Swarmling  |     |       |       |     |     |     |  X  |  X  |     |     |
| Newbie     |     |       |       |     |     |     |     |     |     |     |