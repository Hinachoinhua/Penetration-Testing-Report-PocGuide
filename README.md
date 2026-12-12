# Penetration Testing Report: PocGuide

**Application**: PocGuide  
**Technology Stack**: React + Node.js / Express  
**Testing Type**: Black-box  
**Date**: August 2026  
**Project**: IAP491.01 – FPT University Can Tho

## Overview

PocGuide is a web application built with React (frontend) and Node.js/Express (backend). The assessment focused on authentication, authorization, injection flaws, and session management issues.

## Scope

- Authentication and registration flows
- User data endpoints
- File upload functionality
- CORS configuration
- Token handling mechanisms

## Key Findings

| Finding | OWASP Top 10 | Severity |
|---------|--------------|----------|
| Unauthenticated access to complete user list | A01:2021 Broken Access Control | Critical |
| NoSQL regular-expression injection | A03:2021 Injection | Critical |
| Username enumeration via login responses | A07:2021 Identification and Authentication Failures | High |
| Missing account lockout and bypassable IP-based controls | A07:2021 | High |
| Access and refresh tokens returned in response body and stored in localStorage | A02:2021 Cryptographic Failures / A07:2021 | High |
| Regular Expression Denial of Service (ReDoS) | A04:2021 Insecure Design | High |
| CORS misconfiguration | A05:2021 Security Misconfiguration | High |
| Insufficient file upload controls | A04:2021 / A08:2021 | High |

## Methodology

Black-box testing was performed using Burp Suite, custom scripts, and manual analysis of API responses. Focus areas included authentication bypass, injection vectors, and token lifecycle management.

## Attack Chain Summary

Unauthenticated user enumeration combined with NoSQL injection and weak rate limiting could lead to account compromise. Token exposure in responses and localStorage further increased the risk of session hijacking, especially when combined with permissive CORS configuration.

## Recommendations

- Enforce authentication on all user-related endpoints
- Sanitize and validate NoSQL queries to prevent regex injection
- Implement proper account lockout and rate limiting
- Avoid returning tokens in response bodies; use secure, HttpOnly cookies
- Restrict CORS to trusted origins only
- Validate and sanitize file uploads
- Review regular expressions for ReDoS risks

## Disclaimer

This assessment was conducted for academic purposes in an authorized environment. Sensitive details have been omitted.
