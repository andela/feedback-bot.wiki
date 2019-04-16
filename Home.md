Feedback Bot Slack integration allows us to perform certain team-oriented operations from within Slack.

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
* Alternatively, if you prefer to enter the feedback yourself (instead of marking an existing Slack message as feedback) you can run the `/feedback-bot` slash command.
    * ![image](https://user-images.githubusercontent.com/6097630/56217944-fded7980-605b-11e9-88de-205b231f9fa4.png)
* Click the `Record Feedback...` button
    * ![image](https://user-images.githubusercontent.com/6097630/56219138-237b8280-605e-11e9-9e1e-b065ba17bf7d.png)
* This brings up a __Record Feedback__ dialog similar to the one shown earlier on this page, the only difference being that you now have a __Feedback__ text area where you can manually enter the piece of feedback to record.
    * ![image](https://user-images.githubusercontent.com/6097630/56220067-b668ec80-605f-11e9-82ff-f62409b83512.png)
* After you submit the dialog you get a confirmation that the feedback has been recorded. This confirmation will be sent either as an [_ephemeral_ message](https://api.slack.com/methods/chat.postEphemeral) (as shown below) or a direct message from the `Feedback Bot`.
    * ![image](https://user-images.githubusercontent.com/6097630/56220628-a9003200-6060-11e9-85c4-304ac5c17f2f.png)
* The users being targeted by the recorded feedback are also informed of the feedback via direct messages from the `Feedback Bot`.
    * ![image](https://user-images.githubusercontent.com/6097630/56220755-e06ede80-6060-11e9-9493-f9a67d645933.png)

### Feedback Analytics
Go [here](Feedback-Analytics).
