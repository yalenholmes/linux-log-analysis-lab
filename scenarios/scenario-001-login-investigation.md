# Scenario 001: Investigating Login Activity

## Objective

Identify login activity recorded in the system authentication logs.

## Investigation Steps

1. Viewed authentication logs

Command used:

cat /var/log/auth.log

2. Filtered login events

Command used:

grep login /var/log/auth.log

## Findings

The log file recorded successful login events and sudo usage.

## Lessons Learned

Authentication logs are useful for tracking user access and detecting suspicious activity.