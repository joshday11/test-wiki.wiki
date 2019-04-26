# Test Search Thing

## Background

some background words

### References

* http://www.google.com

## Description

Detects something

## Framework Mapping

* https://www.sans.org/media/critical-security-controls/critical-controls-poster-2016.pdf
* https://attack.mitre.org/matrices/enterprise/
* https://www.nist.gov/document-3764

### CIS 20

* CIS 5
* CIS 20

### Kill Chain Phases:

* Actions on Objective

### ATT&CK

#### [T1078: Valid Accounts](https://attack.mitre.org/techniques/T1078/)
##### Tactic: Defense Evasion, Persistence, Privilege Escalation, Initial Access

#### [T1199: Trusted Relationship](https://attack.mitre.org/techniques/T1199/)
##### Tactic: Initial Access

### NIST

* PR.AC4
* PR.AT-2
* PR.PT-3
* PR.DS-1
* DA.AE-2
* PR.MA-1

### ES Correlation Search


### Search

```
| rest /services/authentication/users 
| `some_other_search`
```


### Time Range

Earliest: -5m  
Latest: now  
Cron Schedule: */15 * * * *

### Scheduling Window

Scheduling: Real Time  
Schedule Window: 5 mins  
Schedule Priority: Default

### Trigger Conditions

Number of results > 0

### Throttling

Duration: 1 day  
Fields: user, dest, capabilities

### Adaptive Responses

#### Risk Analysis

Risk Score: 60  
Risk Object Field: user  
Risk Object Type: user

#### Notable

Title: TITLE_HERE!  
Description: User has done bad things.  
Security Domain: Audit  
Severity: Medium  
Drill Down Name: Bad thing detected for $user$  
Drill Down Search:
```
| some_drill_down search here
```
