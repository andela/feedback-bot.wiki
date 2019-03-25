Andela Teams Slack integration allows us to perform certain team-oriented operations from within Slack.

### Creating Repos/Projects
* Run the `/team` or `/teams` Slack command.
    * ![image](https://user-images.githubusercontent.com/6097630/52911289-fdc23f00-32a1-11e9-832a-ed894b5b1d79.png)
* Click the `Create Team` button.
    * ![image](https://user-images.githubusercontent.com/6097630/52911347-dae45a80-32a2-11e9-9158-ef13acef8873.png)
    * Note that most buttons are visible to only Learning Facilitators. Users who are not Learning Facilitators may get to see only the `Help` button.
* Enter the name of your team and the name of the project the team will be working on, and submit.
    * ![image](https://user-images.githubusercontent.com/6097630/52911367-39113d80-32a3-11e9-892b-e1ab8ce69e7c.png)
* You will be presented with buttons bearing possible names for the Github repo and PT project you wish to create. Click any of the buttons.
    * ![image](https://user-images.githubusercontent.com/6097630/52911407-bc329380-32a3-11e9-8ec8-4b5bbdbede17.png)
* You may also want to customize the Github repo and Pt project. To do this click `Custom...` and fill the dialog that comes up.
    * ![image](https://user-images.githubusercontent.com/6097630/52911463-66aab680-32a4-11e9-8ea4-a060a9d228b0.png)

### Joining or Leaving Repos/Projects
* After a Github repo or PT project is created, the app sends the URL to the repo/project to you.
    * ![image](https://user-images.githubusercontent.com/6097630/53237574-54ab8800-3697-11e9-99bc-d8f473fb3937.png)
* Share this URL with people you want to be added to the repo/link, asking them to find and click the action item `Join repo/project` to join.
    * ![image](https://user-images.githubusercontent.com/6097630/52913026-d5ded580-32b9-11e9-9744-b442ab83d802.png)
    * If this action item isn't visible, you'll have to search for it in __More message actions...___
    * ![image](https://user-images.githubusercontent.com/6097630/52912029-0ddf1c00-32ac-11e9-8bd9-84b0c7729fc7.png)
* Those who click the `Join repo/project` action item will be added with the default membership permissions to the repo/project. You can proceed to upgrade or downgrade their memberships on the respective services.
* To leave a repo/project click the `Leave repo/project` action item on the URL of that repo/project.
* To avoid abuse of this feature, only repos/projects created using this app can be joined or left this way.

### Record Feedback, Anytime
You no longer have to wait until the time to rate fellows on LMS or Pulse to record feedback. You can do this anytime. (This feature is available only to Learning Facilitators.)
* You can mark any message on Slack as feedback irrespective of the user who posted the message and irrespective of the channel (public channel, private channel, DM, multi-DM,...) in which the message was posted.
* Having identified the message you want to save as feedback, find and click the `Mark as feedback...` action item on that message.
    * ![image](https://user-images.githubusercontent.com/6097630/52911992-98734b80-32ab-11e9-9ad8-f6cd17888b5f.png)
    * If this action item isn't visible, you'll have to search for it in __More message actions...___
    * ![image](https://user-images.githubusercontent.com/6097630/52912029-0ddf1c00-32ac-11e9-8bd9-84b0c7729fc7.png)
* A dialog will show up, giving you the opportunity to supply relevant info.
    * ![image](https://user-images.githubusercontent.com/6097630/52912161-eab56c00-32ad-11e9-86ba-b4d28917048e.png)
* Note that the skills with a subscript `b` suffixed to their names are skills that apply to _D0B_ only.
    * ![image](https://user-images.githubusercontent.com/6097630/52912189-4d0e6c80-32ae-11e9-9fd6-bc0ecaf6051f.png)
* Feedback can be given on a job well-done or an area of improvement.
    * ![image](https://user-images.githubusercontent.com/6097630/52912205-8cd55400-32ae-11e9-9e08-186aa4b72865.png)
* After you submit the dialog you get a confirmation that the feedback has been recorded. This confirmation will be sent either as an [_ephemeral_ message](https://api.slack.com/methods/chat.postEphemeral) (as shown below) or a direct message from the __Andela Teams__ bot.
    * ![image](https://user-images.githubusercontent.com/6097630/52912240-e178cf00-32ae-11e9-8eed-663580c274f7.png)
* The users being targeted by the recorded feedback are also informed of the feedback via direct messages from the `Andela Teams` bot.

### Feedback Analytics
_Coming soon!_
