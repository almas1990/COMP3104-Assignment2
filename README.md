# COMP 3104 DevOps Assignment 2

This lab uses two Ubuntu Server 24.04 LTS guests in Oracle VirtualBox.

- VM 1 hosts Java, Jenkins, Docker, and Git. Jenkins is accessible from the Windows host at http://localhost:8080/.
- VM 2 hosts Java, PostgreSQL, and SonarQube Community Build. SonarQube is accessible from the Windows host at http://localhost:9000/.

The ports are forwarded to localhost while the respective VM is running.
