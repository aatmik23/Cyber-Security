# Windows Event Log Analysis

## Objective

To open Windows Event Viewer, understand event fields and important Event IDs, and filter events by ID.

## Tools Used

- Windows Event Viewer.

## What I Did

1. I opened Event Viewer and selected Windows Logs.

![Windows Logs in Event Viewer](../../assets/Pasted%20image%2020260810002912.png)

*Figure: Event Viewer showing Windows Logs: Application with 324 events, Security with 1,161 events, Setup with 3 events, System with 2,365 events, and Forwarded Events with 0 events.*

2. I opened the properties of one event to see its fields.

![Event Properties for Event 4672](../../assets/Pasted%20image%2020260810003103.png)

*Figure: Event Properties for Event 4672, Microsoft Windows security auditing: "Special privileges assigned to new logon" for the Administrator account, in the Security log.*

3. I studied the event fields:
   - **Description:** Detailed information of the activity.
   - **Log Name:** The log file name.
   - **Logged:** The time of the activity.
   - **Event ID:** A unique identifier for a specific activity.
4. I studied the important Event IDs.

| Event ID | Description |
| -------- | ----------- |
| 4624 | A user account successfully logged in |
| 4625 | A user account failed to log in |
| 4634 | A user account successfully logged off |
| 4720 | A user account was created |
| 4724 | An attempt was made to reset an account's password |
| 4722 | A user account was enabled |
| 4725 | A user account was disabled |
| 4726 | A user account was deleted |

5. I used the filter. The screenshot shows the Filter Current Log window for the Security log, with Event ID `4624` entered.

![Filtering the Security log](../../assets/Pasted%20image%2020260810003318.png)

*Figure: The Filter Current Log window, with the Security log selected and Event ID 4624 entered in the includes/excludes box.*

6. In the exercise, I filtered for Event ID 4720, which means a user account was created. The screenshots show parts of the resulting event.

![Subject of the 4720 event](../../assets/Pasted%20image%2020260810003718.png)

*Figure: Part of the event details showing the Administrator account as the subject.*

![New account name in the 4720 event](../../assets/Pasted%20image%2020260810003735.png)

*Figure: Part of the event details showing the SAM Account Name as "hacked", with display name and home directory not set.*

![Logged time of the 4720 event](../../assets/Pasted%20image%2020260810003841.png)

*Figure: Part of the event details showing it was logged on 6/7/2024 at 12:56:27 PM, under the User Account Management task category.*

7. I then filtered for Event ID 4724, which means an attempt was made to reset an account's password.

![Event Properties for Event 4724](../../assets/Pasted%20image%2020260810004225.png)

*Figure: Event Properties for Event 4724 in the Security log, under User Account Management, with the Administrator account as the target account.*

## Findings

- The Windows Logs list showed Application (324 events), Security (1,161 events), Setup (3 events), System (2,365 events), and Forwarded Events (0 events).
- Event 4672 records that special privileges were assigned to a new logon. The account shown was Administrator.
- The filter window accepts Event IDs, including ranges, and excludes IDs typed with a minus sign first.
- The 4720 event showed a new account with the SAM Account Name "hacked". It was logged on 6/7/2024 at 12:56:27 PM under User Account Management.
- The 4724 event was in the Security log under User Account Management, with Administrator as the target account.

## What I Learned

- Event Viewer groups logs under Windows Logs, such as Application, Security, and System.
- Each event has a description, log name, logged time, and Event ID.
- Event IDs identify specific activities, such as 4624 for a successful logon and 4720 for account creation.
- Filtering by Event ID makes it easy to find account creation and password reset events.

## Conclusion

Windows Event Viewer is a useful tool for log analysis. Filtering the Security log by Event ID quickly shows logons, account creation, and password reset attempts.
