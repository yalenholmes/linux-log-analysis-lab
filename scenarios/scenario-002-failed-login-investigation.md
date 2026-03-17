# Scenario 002: Failed Login Investigation

## Objective

Investigate authentication failures recorded in Linux system logs.

## Problem

Multiple failed login attempts were detected on the system.

## Investigation Steps

1. Generated login failures using an invalid user.

Command used:

su fakeuser

2. Searched authentication logs for failed login events.

Command used:

grep "Failed" /var/log/auth.log

## Findings

The authentication log recorded failed login attempts from an invalid user.

These entries indicate unsuccessful login attempts.

## Lessons Learned

Authentication logs can reveal unauthorized login attempts and are important for security monitoring.