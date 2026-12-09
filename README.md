<p align="center">
  <a href="https://github.com/Breezeware-OS/"><img src="https://github.com/user-attachments/assets/07f2efc7-111f-4dee-b775-98fa8743e2c6" alt="Dynamo" width="320"></a>
</p>

<p align="center">
  A modular Java and Spring Boot framework for building business applications and internal tools.
</p>

<p align="center">
  <a href="http://www.apache.org/licenses/LICENSE-2.0"><img alt="License: Apache 2.0" src="https://img.shields.io/static/v1?label=License&message=Apache%202.0&color=555"/></a>
  <a href="https://breezeware.net/"><img alt="Dynamo Framework: 1.44.0" src="https://img.shields.io/static/v1?label=Dynamo&message=1.44.0&color=555"/></a>
  <a href="https://www.java.com/en/"><img alt="Java: 17" src="https://img.shields.io/static/v1?label=Java&message=17&color=555"/></a>
  <a href="https://spring.io/projects/spring-boot"><img alt="Spring Boot: 3.2.5" src="https://img.shields.io/static/v1?label=Spring%20Boot&message=3.2.5&color=555"/></a>
</p>

<p align="center">
  <a href="https://breezeware.net/">Website</a> ·
  <a href="https://youtu.be/Gi6kUB-gNXE">Demo</a> ·
  <a href="https://breezeware-os.github.io/dynamo-docs/">Documentation</a>
</p>

---

## Overview

Dynamo is a set of Java libraries for building enterprise applications on Spring Boot. Each library covers one concern (authentication, AWS integration, workflow, forms, AI and so on), so you add only the modules you need.

- Pre-built modules for common enterprise features
- Dynamic entities and multiple multi-tenancy models
- Built on Java, Spring Boot, Spring AI, Hibernate, PostgreSQL, Camunda and React
- Open to customization and integration with existing systems

## Contents

- [Libraries](#libraries)
- [Getting Started](#getting-started)
- [Building From Source](#building-from-source)
- [Release Notes](#release-notes)
- [License](#license)
- [Support](#support)

## Libraries

| Module | Purpose |
|---|---|
| `dynamo-ai` | AI capabilities with Spring AI and OpenAI |
| `dynamo-auth` | Authentication with FusionAuth and Active Directory |
| `dynamo-aws` | AWS integration (SNS, S3, DynamoDB) |
| `dynamo-batch` | Batch processing |
| `dynamo-csv` | CSV parsing and generation with OpenCSV |
| `dynamo-form-builder` | Form definitions and data with Jackson |
| `dynamo-generics-crud` | Generic CRUD layer with JPA and QueryDSL |
| `dynamo-iac` | Infrastructure as code with AWS CDK |
| `dynamo-image` | Image processing with ImgScalr |
| `dynamo-logging` | Centralized logging with Log4j2 |
| `dynamo-pages` | Markdown pages with CommonMark |
| `dynamo-push-notification` | Push notifications through AWS SNS |
| `dynamo-sdk-lib-bom` | Bill of materials for consistent versions |
| `dynamo-user-management` | User management with AWS Cognito |
| `dynamo-utils` | Common utilities, validation and exceptions |
| `dynamo-workflow` | Workflow with Camunda BPM |

## Getting Started

### Prerequisites

- Java 17+
- Maven 3.x
- Spring Boot 3.2.x
- An AWS account, for the AWS-backed modules
- PostgreSQL, for the persistence modules (optional)

### Adding a module

```xml
<dependency>
    <groupId>net.breezeware.dynamo</groupId>
    <artifactId>dynamo-{module}</artifactId>
    <version>{version}</version>
</dependency>
```

For example:

```xml
<dependency>
    <groupId>net.breezeware.dynamo</groupId>
    <artifactId>dynamo-auth</artifactId>
    <version>1.44.0</version>
</dependency>
```

Configuration differs by module. See the [documentation](https://breezeware-os.github.io/dynamo-docs/) for setup details.

## Building From Source

```bash
git clone https://github.com/Breezeware-OS/dynamo-framework.git
cd dynamo-framework
mvn clean install
```

Then add the modules you need to your `pom.xml` as shown above.

## Release Notes

Only **v1.44.0** is currently supported.

| Version | Changes |
|---|---|
| 1.44.0 | Added push notification support. |
| 1.43.0 | Updated Spring AI to 1.0.0-SNAPSHOT. |
| 1.42.0 | Added AI module using Spring AI. |
| 1.40.0 | Added generative AI module. |
| 1.39.0 | Migrated `javax` packages to Jakarta. |
| 1.38.0-SNAPSHOT | Updated parent version (`dynamo-parent-lib`). Removed deprecated `WebSecurityConfigurerAdapter`. |
| 1.36.0 | Added Docs module to create, update, retrieve, delete, upload and download Markdown docs with CommonMark. |
| 1.35.0 | Added dynamic table creation and management for form submissions, integrated with the Form Builder service. |
| 1.34.0 | Added secure publishable links to Form Builder. Added Form Invitation entity and service. |
| 1.33.0 | Added publishable links to Form Builder. Added Form Response entity and service. |
| 1.32.2 | Updated parent version (`dynamo-parent-lib`). |
| 1.32.1 | Refactored image compression module. |
| 1.32.0 | Added image compression module using ImgScalr. |
| 1.31.0 | Added Bean Utils for partial bean representation. Added `@ValidUUID` validator. |
| 1.30.0 | Added CSV read service using OpenCSV. |
| 1.29.0 | Added bulk deletion to generic services. |
| 1.28.0 | Moved Workflow module from Camunda 8 to Camunda 7. Updated Form service naming. |
| 1.27.0 | Added workflow support using Camunda. |
| 1.26.1 | Added `EnableGlobalMethodSecurity` to web security config. |
| 1.26.0 | Added user retrieval by role and group in User Management. |
| 1.25.0 | Added Form Builder support. |
| 1.24.0 | Added User Management module (database and AWS Cognito). Added sorted and unsorted list retrieval to generic services. |
| 1.23.0 | Added common HTTP security config in Auth. Renamed Auth package. Renamed `dynamo-sdk-bom` to `dynamo-sdk-lib-bom`. |
| 1.20.1 | Refactored AWS SES mail service. |
| 1.20.0 | Added email template retrieval in AWS SES. Added MapStruct. |
| 1.19.0 | Added `NoSuchElementException` and `IllegalArgumentException` handling. Added `ValidationExceptionUtils`. |
| 1.18.0 | Refactored exceptions and exception handler. Added Maven Compiler Plugin with MapStruct. |
| 1.17.2 | Refactored Auth. |
| 1.17.1 | Added BCC support to email templates. |
| 1.17.0 | Refactored Auth. |
| 1.16.2 | Refactored reset password workflow. Added Azure Active Directory and SMTP email profiles. |
| 1.16.1 | Added HTML email support to AWS SES. |
| 1.16.0 | Added Azure Active Directory support. |
| 1.15.2 | Refactored DynamoDB test method. |
| 1.15.1 | Reset password now sends a templated email instead of SMTP. |
| 1.15.0 | Added DynamoDB support using AWS SDK v2. |

## License

Dynamo is released under the [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0). Most of its libraries use the same license.

## Support

For business inquiries, technical support or issues, contact [support@breezeware.net](mailto:support@breezeware.net).
