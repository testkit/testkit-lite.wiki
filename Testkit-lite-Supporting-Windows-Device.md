# Overview
This solution is for executing test cases on Windows device. main components：
* testkit-lite is the command line interface(CLI) of Testkit-lite. Which provides comprehensive options for web/core testing and supports cross platform. comm-module and test-engine are included in testkit-lite.
* testkit-stub is a native process running on test target, which work as proxy between test suite and testkit-lite.
* Apache TcpMon is a HTTP proxy. which work on automatically forward HTTP require and response between different port and host.
* stub-demon is a powershell script to provide single-thread HTTP server for managing stub operations including checking, launching and killing.

# Architecture
