---
title: Audit Log Management Policy
description: Shorebird Audit Log Management Policy
template: doc
---

## Overview

Code Town, Inc. (D/B/A “Shorebird”) employs a robust logging system, tracking
detailed information on actions within production systems, including the
initiator, timing, and origin of each action. This is the foundation of a
comprehensive audit system that allows Shorebird employees to identify and
remediate any security incidents that occur on the platform.

## Policy Statements

1. All Shorebird production systems must log any security related events. This
   includes but is not limited to:

   a. Login attempts

   b. Administration account actions

   c. Any changes to a user's privileges

   Start, stop and crash records from Shorebird's own application services are
   operational logs, not audit logs. A security related event that occurs at the
   same time is still logged under this statement.

2. An audit record of each security related event in statement 1 must be
   securely transmitted from the production system to a dedicated tamper evident
   audit log datastore. Other logs, including copies used for alerting, are
   retained as the
   [Logging & Monitoring Policy](/compliance/logging-monitoring-policy/) states.

3. The dedicated audit log datastore must have sufficient storage capacity to
   retain audit logs for at minimum of 12 calendar months.

4. All audit logs must be handled according to any Privacy regulation that
   covers the data collected by the audit log system.

5. High-risk audit events must be regularly reviewed and any indications of a
   security incident identified in accordance with the Incident Response Policy.
