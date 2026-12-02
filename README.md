
# EXPERIMENT – AWS CLOUDTRAIL ACTIVITY AUDITING

**Name:** Harini V

# AUDITING AND ANALYZING AWS CLOUD ACTIVITIES USING CLOUDTRAIL

## Objective

To monitor, identify, and analyze AWS cloud activities using **AWS CloudTrail**. To examine CloudTrail events based on event time, user identity, event name, event source, AWS Region, read-only status, and error status, and understand how CloudTrail helps in auditing cloud activities.

---

# PART A — ACCESS AWS CLOUDTRAIL

## Step 1: Login to AWS

1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. In the AWS search bar, type **CloudTrail**.
4. Select **AWS CloudTrail**.

**Screenshot 1: AWS CloudTrail Dashboard**
<img width="1525" height="726" alt="image" src="https://github.com/user-attachments/assets/092c166d-81e8-4dcc-a381-5542c009b557" />


## Step 2: Open Event History

1. In the CloudTrail navigation menu, select **Event history**.
2. CloudTrail displays recent AWS activity.
3. Review the available events.

The Event History page may display information such as:

- Event time
- Username
- Event name
- Event source
- Resource type
- Resource name

**Screenshot 2: CloudTrail Event History**
<img width="1506" height="720" alt="image" src="https://github.com/user-attachments/assets/3d0b0f70-3079-420d-9f1a-c238ef2e175e" />


---

# PART B — ANALYZE A CLOUDTRAIL EVENT

## Step 3: Select an Event

1. From the Event History list, select an S3-related event.
2. Click the event to open its details.
3. Examine the event information and the event record/JSON.
4. For this experiment, a **CreateBucket** event can be used.

## Step 4: Analyze the CreateBucket Event

The **CreateBucket** event indicates that an Amazon S3 bucket creation operation occurred.

Record the following information:

| Parameter | Observation |
|---|---|
| Event Time | December 02, 2026, 09:18:36 (UTC+05:30) |
| User Name | root |
| Event Name | CreateBucket |
| Event Source | s3.amazonaws.com |
| AWS Region | ap-south-1 |
| Read-only | false |
| Error Code | - |
| Activity | S3 bucket creation |

### Meaning of Important Fields

| Field | Meaning |
|---|---|
| Event Time | Time at which the activity occurred |
| User Name | User/identity associated with the activity |
| Event Name | AWS operation that was performed |
| Event Source | AWS service that generated the event |
| AWS Region | Region where the activity occurred |
| Read-only | Indicates whether the event was only a read operation or involved a change |
| Error Code | Indicates whether an error occurred |

**Screenshot 3: CreateBucket Event Details**

<img width="1499" height="678" alt="image" src="https://github.com/user-attachments/assets/bcf55ddd-e408-4247-8bc3-030310997ab8" />


<img width="1506" height="710" alt="image" src="https://github.com/user-attachments/assets/954b559d-c00c-4fad-9aa3-b71be20393db" />


---

# PART C — IDENTIFY ANOTHER CLOUDTRAIL EVENT

## Step 5: Select Another Event

1. Return to **CloudTrail → Event history**.
2. Select another event.
3. Open its details.
4. Record the important fields.

For example, an event such as:

**AutomatedDefaultVpcCreation**

may be present.

This event is associated with Amazon EC2.

## Step 6: Analyze the Second Event

Record the following information:

| Parameter | Observation |
|---|---|
| Event Time | October 31, 2026, 10:38:04 (UTC+05:30) |
| User Name | root |
| Event Name | CreateSecurityGroup |
| Event Source | ec2.amazonaws.com |
| AWS Region | ap-south-1 |
| Read-only | false |
| Error Code | - |
| Activity | Create Security Group |

**Screenshot 4: Second CloudTrail Event Details**

<img width="1510" height="729" alt="image" src="https://github.com/user-attachments/assets/b2d1477a-a256-45cd-b17d-e953bd1ce98d" />


<img width="1511" height="709" alt="image" src="https://github.com/user-attachments/assets/d9e285de-01af-4859-89a0-21fee7e868f4" />


---

# PART D — COMPARE THE EVENTS

## Step 7: Prepare the Audit Comparison

Compare the two CloudTrail events.

| Parameter | Event 1 | Event 2 |
|---|---|---|
| Event Time | __________ | __________ |
| User Name | __________ | __________ |
| Event Name | CreateBucket | AutomatedDefaultVpcCreation |
| Event Source | s3.amazonaws.com | ec2.amazonaws.com |
| AWS Region | __________ | __________ |
| Read-only | __________ | __________ |
| Error Code | __________ | __________ |
| Activity | S3 bucket creation | Automated VPC creation |

---

# PART E — SECURITY AUDIT ANALYSIS

## Step 8: Identify Who, What, When and Where

For each event, identify the following:

### WHO?
Who or which identity performed/generated the activity?

### WHAT?
What AWS operation was performed?

### WHEN?
At what date and time did the activity occur?

### WHERE?
In which AWS Region did the activity occur?

### RESULT?
Was the operation successful or did it generate an error?

## Step 9: Prepare the Final Audit Table

Prepare a final table based on the CloudTrail event observations.

| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
|---|---|---|---|---|---|---|---|
| __________ | __________ | CreateBucket | Amazon S3 | __________ | __________ | __________ | S3 bucket creation |
| __________ | __________ | CreateSecurityGroup | Amazon EC2 | __________ | __________ | __________ | Automated VPC creation |

---

# PART F — SCREENSHOTS TO SUBMIT

Capture the following screenshots as evidence of the experiment:

1. AWS CloudTrail Dashboard
2. CloudTrail Event History
3. CreateBucket Event Details
4. Second CloudTrail Event Details
5. Final Audit/Observation Table

---

# RESULT

The cloud activities in AWS were successfully audited using **AWS CloudTrail Event History**. Different AWS events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status.

The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
