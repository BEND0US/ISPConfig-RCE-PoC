# ISPConfig – Authenticated Remote Code Execution

## Description

An unrestricted file upload vulnerability in the Language Editor's Import functionality of ISPConfig allows an authenticated administrator to achieve remote code execution.
The vulnerability is caused by insufficient validation of imported language files, resulting in the creation of executable PHP files within a web-accessible directory.

## Affected Versions

- ISPConfig <= 3.3.0p2

## Fixed Version

- ISPConfig 3.3.0p3

## Proof of Concept

The accompanying video demonstrates the vulnerability in a controlled test environment, including the language file import process and verification of PHP code execution.

## Vulnerability Details

- Vulnerability Type: Unrestricted File Upload
- CWE: CWE-434
- Authentication Required: Yes
- Required Privileges: Administrator
- Impact: Remote Code Execution

## Responsible Disclosure

The vulnerability was reported to the ISPConfig development team and subsequently fixed in version 3.3.0p3.

## References

- https://www.ispconfig.org/blog/ispconfig-3-3-0p3-released-security-update/

## Researcher

Dogus Demirkiran (BEND0US)
