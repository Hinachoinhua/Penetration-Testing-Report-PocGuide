# Penetration Testing Report: PocGuide

**Application**: PocGuide  
**Technology Stack**: React + Node.js / Express (MongoDB)  
**Testing Type**: Black-box  
**Date**: August 2026  

## Overview
PocGuide is a modern web application using React frontend and Node.js/Express backend with MongoDB. Testing focused on API security, authentication, and injection vulnerabilities common in NoSQL environments.

## Key Findings (Detailed)

### 1. Unauthenticated Access to User List
- **Severity**: Critical
- **CWE**: CWE-200 (Exposure of Sensitive Information), CWE-284 (Improper Access Control)
- **Related CVE Pattern**: Similar to CVE-2023-28432, CVE-2021-44228 (information disclosure class)
- **Technical Detail**: Endpoint trả về danh sách user đầy đủ mà không yêu cầu authentication. Root cause là thiếu middleware kiểm tra quyền trên route.
- **Impact**: Lộ toàn bộ thông tin người dùng, hỗ trợ tấn công tiếp theo (enumeration, targeted attack).

### 2. NoSQL Regular Expression Injection
- **Severity**: Critical
- **CWE**: CWE-943 (Improper Neutralization of Special Elements in Data Query Logic)
- **Related CVE**: CVE-2021-32095 (NoSQL injection class), CVE-2019-10758
- **Technical Detail**: Ứng dụng cho phép truyền regex trực tiếp vào query MongoDB mà không sanitize. Attacker có thể bypass authentication hoặc extract data bằng regex.
- **Impact**: Authentication bypass, data extraction.

### 3. Token Exposure in Response Body + localStorage
- **Severity**: High
- **CWE**: CWE-522 (Insufficiently Protected Credentials), CWE-922 (Insecure Storage of Sensitive Information)
- **Related CVE**: CVE-2022-23529 (JWT related), CVE-2018-0114 (JWT vulnerabilities class)
- **Technical Detail**: Access token và refresh token được trả về trong JSON response và lưu vào localStorage. Không sử dụng HttpOnly cookie.
- **Impact**: Dễ bị XSS dẫn đến token theft.

### 4. ReDoS (Regular Expression Denial of Service)
- **Severity**: High
- **CWE**: CWE-1333 (Inefficient Regular Expression Complexity)
- **Related CVE**: CVE-2019-11358, CVE-2021-23343
- **Technical Detail**: Regex không được giới hạn độ phức tạp, có thể bị tấn công bằng input đặc biệt gây CPU spike.

### 5. CORS Misconfiguration
- **Severity**: High
- **CWE**: CWE-942 (Permissive Cross-domain Policy with Untrusted Domains)
- **Related CVE**: CVE-2020-11022 (CORS related patterns)

## Attack Chain
Unauthenticated user enumeration → NoSQL injection → Account compromise → Token theft via XSS + CORS.

## Recommendations
- Bắt buộc authentication trên mọi endpoint chứa dữ liệu nhạy cảm.
- Sanitize và sử dụng parameterized query với MongoDB.
- Chuyển token sang HttpOnly + Secure + SameSite cookie.
- Giới hạn độ phức tạp regex hoặc dùng thư viện an toàn.
- Cấu hình CORS chặt chẽ (chỉ cho phép origin cụ thể).
