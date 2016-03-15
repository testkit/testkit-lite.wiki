# Overview
This solution is for executing test cases on Windows device. main components：
* testkit-lite is the command line interface(CLI) of Testkit-lite. Which provides comprehensive options for web/core testing and supports cross platform. comm-module and test-engine are included in testkit-lite.
* testkit-stub is a native process running on test target, which work as proxy between test suite and testkit-lite.
* Apache TcpMon is a HTTP proxy. which work on automatically forward HTTP require and response between different port and host.
* stub-demon is a powershell script to provide single-thread HTTP server for managing stub operations including checking, launching and killing.

# Architecture

![](https://github.com/testkit/testkit-lite/blob/master/doc/resources/Window_solution.png)

**testkit-stub** provide additional rest API：
* **execute_cmd** and **execute_async_cmd**: for executing "xwalk.exe" and corresponding command for checking "xwalk.exe" status.
* **powershell_install** and **powershell_uninstall**: for executing powershell scripts to download and install/uninstall test suite msi files.

# Deployment
## Deployment on Ubuntu Host
On Ubuntu host, below components have to be installed.
* testkit-lite
* tinyweb

###　Testkit-lite Deployment
Please refer [testkit-lite installation](https://github.com/testkit/testkit-lite/wiki/Testkit-lite) command for executing test suites on Windows device:

`$testkit-lite -f <TEST_DEFINITION_XML_PATH>/tests.xml --comm windowshttp --deviceid <WINDOWS_DEVICE_IP_ADDRESS>`
### Tinyweb Deployment
Please refer [Tinyweb installation on Ubuntu Host](https://github.com/testkit/testkit-lite/wiki/Testkit-lite) for installing tinyweb on Ubuntu. After the tinyweb is installed, docroot should be deployed.
* Get the docroot package webapi-server-docroot-tests from test suites release packages
* Unzip the package webapi-service-docroot-tests
