# portswigger-sql-injection-union-attacks
Professional write-ups for SQL Injection UNION-based attacks from PortSwigger Web Security Academy (Practitioner level), including column enumeration, text-based column identification, and data extraction.


# SQL Injection UNION Attack – Practitioner Labs

## Platform
PortSwigger Web Security Academy

## Category
SQL Injection (UNION-based)

## Author
Chamika Jayasooriya  
Cybersecurity Student | Penetration Tester

## Overview
This repository contains professional security lab write-ups for SQL Injection
UNION-based attacks performed on PortSwigger Web Security Academy
(Practitioner level).

The labs demonstrate real-world exploitation techniques caused by improper
input validation and insecure database query handling.

## Objectives
- Identify SQL Injection vulnerabilities
- Determine the number of columns returned by SQL queries
- Identify columns compatible with string-based data
- Extract sensitive data using UNION-based SQL Injection
- Perform administrator account takeover using extracted credentials

## Labs Covered

### Lab 1: SQL Injection UNION Attack – Determining the Number of Columns
- Identified a UNION-based SQL Injection vulnerability
- Determined the number of columns using NULL-based UNION SELECT payloads
- Tool Used: Burp Suite

### Lab 2: SQL Injection UNION Attack – Finding a Column Containing Text
- Identified text-compatible columns
- Used string injection to confirm column data types
- Tool Used: Web Browser (URL manipulation)

### Lab 3: SQL Injection UNION Attack – Retrieving Data from Other Tables
- Extracted usernames and passwords from the `users` table
- Logged in as the administrator using retrieved credentials
- Tool Used: Web Browser (URL manipulation)

## Tools Used
- Burp Suite (Lab 1)
- Web Browser (Lab 2 & Lab 3)

## Impact
Successful exploitation allows attackers to:
- Extract sensitive credentials
- Bypass authentication mechanisms
- Perform account takeover
- Compromise database confidentiality

## Mitigation
- Use prepared statements / parameterized queries
- Implement strict input validation
- Apply least-privilege access to database users
- Suppress detailed database error messages
- Deploy Web Application Firewalls (WAF)

## Disclaimer
This repository is created strictly for educational and ethical penetration
testing purposes. All activities were performed in a legal, controlled lab
environment.

