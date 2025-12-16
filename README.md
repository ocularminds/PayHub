# PayHub: An LLM-based Data Delivery Platform

PayHub is a project designed to learn and implement a modern data delivery platform using a variety of technologies, including Databricks, Kafka, Kinesis, and REST APIs. The project focuses on building a system that can handle real-time data processing, secure data access, and LLM-based data delivery.

## Project Goals

The primary goal of this project is to gain hands-on experience with the following technologies and concepts:

-   **Databricks:** For data processing, analytics, and machine learning.
-   **Kafka and Kinesis:** For real-time data streaming.
-   **REST APIs:** For building data products and enabling integration between services.
-   **Role-Based Access Control (RBAC):** For securing access to data and services.
-   **Model Context Protocol (MCP):** For packaging and delivering data to LLMs.
-   **CI/CD:** For automating the build, test, and deployment processes.
-   **Infrastructure as Code (IaC):** For managing cloud infrastructure.

## Tech Stack

-   **Programming Language:** Java
-   **Framework:** Spring Boot
-   **Cloud Providers:** AWS, Azure
-   **Data Platform:** Databricks
-   **Infrastructure as Code:** Terraform
-   **Streaming:** Kafka, Kinesis
-   **APIs:** REST APIs
-   **Authentication and Authorization:** Azure AD, AWS IAM

## Project Structure

The project will be organized into the following components:

-   **Data Ingestion:** A service that ingests data from various sources and publishes it to Kafka/Kinesis.
-   **Data Processing:** A set of Databricks notebooks and jobs that process the data from Kafka/Kinesis.
-   **Data Delivery:** A service that exposes REST APIs for delivering data to consumers.
-   **RBAC Service:** A service that manages roles and permissions for accessing data and services.
-   **MCP Service:** A service that packages and delivers data to LLMs using the Model Context Protocol.
-   **Infrastructure:** Terraform scripts for provisioning the necessary cloud infrastructure.
-   **CI/CD:** GitHub Actions workflows for automating the build, test, and deployment processes.
