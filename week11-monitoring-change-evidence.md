
# Week 11: Monitoring and Change Evidence

## HarborTech Ticket Summary

Riverside Goods reported that its website became slower after an unexplained configuration change. The web-tier Auto Scaling group also no longer matched its approved capacity. HarborTech reviewed CloudTrail, AWS Config, CloudWatch metrics, CloudWatch Logs, and alarm history to determine what happened.

The evidence shows that the Auto Scaling group was changed from a desired capacity of 3 and maximum size of 4 to a desired capacity of 1 and maximum size of 1. Shortly afterward, website response time increased, the application reported only one healthy target, and the latency alarm entered ALARM. No approved change request was found for this time window.

## Client Impact

Reducing the web tier to one desired instance and a maximum capacity of one leaves the website with less computing capacity to handle normal or increased traffic. It also reduces the system's ability to handle an instance failure without affecting availability.

In this incident, the increased response time and application logs show that website performance was affected after the capacity change. The CloudWatch alarm also indicates that the configured performance threshold was exceeded.

Missing monitoring or incomplete audit records could make it harder for the IT team to detect problems and identify what caused them. Changes that are not connected to approved requests also create accountability and security concerns. This is why monitoring, configuration history, and proper change documentation are important in cloud operations.

## AWS Services Involved

- **Amazon CloudWatch:** Used to monitor AWS resources and application performance.
- **CloudWatch Metrics:** Recorded TargetResponseTime increasing from 0.3 seconds to 2.4 seconds.
- **CloudWatch Logs:** Recorded an application warning showing an upstream response of 2.38 seconds and only one healthy target.
- **CloudWatch Alarms:** The `rg-web-latency-high` alarm changed from OK to ALARM because response time exceeded 1 second for two datapoints.
- **AWS CloudTrail:** Recorded the UpdateAutoScalingGroup API action and the assumed-role identity context and request parameters.
- **AWS Config:** Recorded the configuration history for the `rg-web-asg` Auto Scaling group.
- **Monitoring:** Helped identify the performance problem and determine when it occurred.
- **Audit Evidence:** Provided records of the API activity and configuration change.
- **Configuration History:** Showed the resource settings before and after the change.
- **Amazon Athena:** No Athena query results were included in the supplied evidence packet, so Athena was not used to support this investigation.

## Virtualization Connection

Cloud infrastructure is software-defined, which means virtual servers and other resources can be changed through management consoles, APIs, deployment tools, and automation processes.

An Auto Scaling group controls the capacity of virtual computing resources that support an application. In this incident, its capacity settings were reduced, which affected the available resources supporting the website.

CloudTrail records management activity, AWS Config tracks resource configuration changes, and CloudWatch provides information about system performance. By reviewing these services together, an IT team can understand what changed and how the virtual infrastructure responded.

This is important because cloud infrastructure changes can happen quickly without anyone physically accessing a server.

## Evidence Reviewed

The evidence packet for TKT-2026-0011 contained five records.

| Time | Source | Evidence |
|---|---|---|
| 14:05:12 | CloudTrail | UpdateAutoScalingGroup was called through the RG-WebOps-Role assumed-role context. The request set desired capacity and maximum size to 1. |
| 14:06:03 | AWS Config | Resource rg-web-asg changed from desired capacity 3 to 1 and maximum size 4 to 1. |
| 14:07:00 | CloudWatch Metric | TargetResponseTime increased from 0.3 seconds to 2.4 seconds. |
| 14:07:30 | CloudWatch Logs | Application warning recorded an upstream response of 2.38 seconds and one healthy target. |
| 14:09:00 | CloudWatch Alarm | rg-web-latency-high changed from OK to ALARM after response time exceeded 1 second for two datapoints. |

Additional information from the ticket:

- No approved change request was found for the incident window.
- The supplied CloudTrail trail records management events only.
- The CloudTrail event used an assumed-role identity context.
- The evidence packet did not identify the individual or automation process behind the role session.
- No Athena query results or automation execution records were supplied.

For security reasons, the public Playbook entry does not include the specific session name or source IP address from the CloudTrail record.

## Operational Analysis

**Incident Window:** 14:05:12 through 14:09:00. The evidence packet does not provide a calendar date for these event timestamps.

**Reconstructed Timeline**

1. **14:05:12 — CloudTrail:** An UpdateAutoScalingGroup management event occurred through the RG-WebOps-Role assumed-role context. The request parameters set desired capacity and maximum size to 1.

2. **14:06:03 — AWS Config:** The configuration history for rg-web-asg showed desired capacity changing from 3 to 1 and maximum size changing from 4 to 1. These values matched the CloudTrail request.

3. **14:07:00 — CloudWatch Metrics:** Target response time increased from 0.3 seconds to 2.4 seconds.

4. **14:07:30 — CloudWatch Logs:** The application recorded an upstream response time of 2.38 seconds and only one healthy target.

5. **14:09:00 — CloudWatch Alarm:** The latency alarm changed from OK to ALARM because response time exceeded the configured 1-second threshold for two datapoints.

**Finding — Supported by Evidence**

The web Auto Scaling group was reduced from a desired capacity of 3 and maximum size of 4 to a desired capacity of 1 and maximum size of 1.

CloudTrail recorded the API request, and AWS Config confirmed that the resource configuration actually changed. The CloudWatch metric, application log, and alarm history then showed increased response time and only one healthy target.

The timestamps and matching configuration values strongly support the conclusion that the capacity reduction was the likely cause of the website slowdown and reduced web-tier capacity.

**Assumption — Not Yet Confirmed**

The assumed-role session may have been initiated by a person, deployment tool, or automation process. The available evidence does not establish which one initiated the request.

The absence of an approved change request raises a change-management concern, but it does not prove that the action was malicious or identify a specific person.

**Unresolved Questions**

- Who or what initiated the assumed-role session?
- Was the change made manually or through an automated process?
- Was there an emergency approval or change request that was not included in the evidence packet?
- What is the current Auto Scaling group configuration?
- Has website performance returned to normal?
- Are there additional records outside the supplied management-event evidence?

## Recommendation

The first recommendation is to preserve the CloudTrail, AWS Config, CloudWatch metric, application log, and alarm records with their original timestamps.

An authorized cloud engineer should verify the current Auto Scaling group settings, instance health, target health, and website response times against the approved configuration.

The change-management system and deployment or automation history should also be reviewed to determine whether the capacity change was connected to an approved request.

If the current configuration is still below the approved capacity, the responsible engineer should review a controlled restoration or rollback plan before making any production changes.

After an approved correction, the team should continue monitoring response time, healthy target count, and alarm history to confirm that the website has recovered.

I would not make production configuration changes simply to test the suspected cause.

## Escalation Notes

This incident should be escalated to the cloud operations lead or responsible AWS engineer because a production Auto Scaling group changed without an approved change request appearing in the available records.

The security or identity team should also investigate the assumed-role session to determine whether it originated from an authorized user, service, or automation process.

As a junior cloud operations intern, my responsibility is to document the evidence, preserve the timeline, and report the configuration discrepancy.

I would not accuse an employee, disable an account or role, or independently change production capacity. Those decisions require the appropriate engineering, management, or security authority.

## Lessons Learned

This investigation taught me that monitoring information and audit records are both important when troubleshooting cloud infrastructure.

CloudTrail helped identify the API request, AWS Config confirmed that the configuration actually changed, and CloudWatch metrics, logs, and alarm history showed how the website was affected.

I also learned that one event by itself is not enough to establish the cause of an incident. Reviewing the timestamps and comparing the information from different services creates a stronger explanation.

Another important lesson is to separate confirmed findings from assumptions. An assumed-role session does not automatically identify a specific person, and missing change documentation does not automatically mean that an action was malicious.

Overall, this assignment helped me understand why evidence preservation, accurate incident timelines, and proper escalation are important responsibilities in cloud operations.

## Professional Vocabulary

- **Monitoring:** Regularly checking a system to identify changes in performance, availability, or health.
- **Metric:** A numerical measurement collected over time, such as website response time.
- **Log:** A timestamped record of an application, system, or service event.
- **Alarm:** A monitoring rule that changes state when a metric reaches a configured condition.
- **CloudWatch:** An AWS service used to collect metrics, logs, and alarms for monitoring resources and applications.
- **CloudTrail:** An AWS service that records account activity and API actions, including the identity context used to make a request.
- **AWS Config:** An AWS service that tracks resource configurations and records their history.
- **Audit Trail:** A record of actions and events that helps explain what happened and when.
- **Configuration History:** A record showing how resource settings changed over time.
- **Incident Timeline:** An ordered sequence of events used to reconstruct an incident.
- **Evidence Correlation:** Comparing records from different sources using timestamps, resources, and actions to determine whether they support the same explanation.
