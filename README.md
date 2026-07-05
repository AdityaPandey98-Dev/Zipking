# Zipkin Server

This repository provides the setup and documentation for using Zipkin as the distributed tracing server in a Spring Boot microservices architecture.

Zipkin helps visualize and troubleshoot request flows across multiple microservices by collecting and displaying distributed trace data. It integrates with Spring Boot applications using Micrometer Tracing and enables developers to identify latency, performance bottlenecks, and service dependencies.

## Features

* Distributed Request Tracing
* Trace Visualization
* Performance Monitoring
* Microservices Request Flow Analysis
* Spring Boot 3.x Compatible
* Micrometer Tracing Integration
* Centralized Trace Collection

## Tech Stack

* Java 17+
* Zipkin Server
* Micrometer Tracing
* Spring Boot 3.x
* Maven

## Architecture

```text
               Client Request
                      |
                      v
               API Gateway
                      |
      +---------------+---------------+
      |                               |
      v                               v
 User Service                 Order Service
      |                               |
      +---------------+---------------+
                      |
                      v
                 Zipkin Server
                      |
                      v
              Trace Visualization UI
```

## Prerequisites

* Java 17 or later
* Spring Boot Microservices
* Micrometer Tracing dependency

## Download Zipkin

Download the latest executable JAR from the official Zipkin project:

https://zipkin.io/pages/quickstart

or from Maven Central:

https://repo1.maven.org/maven2/io/zipkin/zipkin-server/

> **Do not commit the downloaded JAR file to this repository.**

## Run Zipkin

```bash
java -jar zipkin-server-<version>-exec.jar
```

Example:

```bash
java -jar zipkin-server-3.5.1-exec.jar
```

## Access the Dashboard

After starting the server, open:

```text
http://localhost:9411
```

## Integration with Spring Boot

Configure your Spring Boot microservices to send tracing data to Zipkin by setting the appropriate tracing properties in `application.properties` or `application.yml`.

## Repository Purpose

This repository contains:

* Zipkin setup documentation
* Configuration examples
* Integration guide for Spring Boot microservices

The Zipkin executable JAR should be downloaded separately from the official source and is intentionally excluded from version control.

## Future Enhancements

* Docker Support
* Docker Compose
* Kubernetes Deployment
* Persistent Storage
* Grafana Integration
* Prometheus Metrics
* OpenTelemetry Support

## Author

**Aditya Pandey**

Java Full Stack Developer

**Tech Stack:** Java • Spring Boot • Microservices • Spring Cloud • React • MySQL • Docker • AWS
