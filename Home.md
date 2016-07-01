**LogJam** is a C# library for logging, tracing, and instrumentation. It aims to provide an easy-to-use and resource-efficient API for developers to expose runtime activity, and a modular architecture that enables straightforward customization.

LogJam includes integrations with popular frameworks like OWIN/Katana (for HTTP Logging), Web API, and XUnit 2.

LogJam features include:
* Log schemas are completely customizable, and are expressed as a C# type
* Both binary and text logging
* Support for logging any number of schemas to a single log target
* Queued background thread logging, enabling near zero performance overhead from logging
* Log targets include:
** `TextWriter`
** Colored (or uncolored) Console output
** Log files and rotating log files
** XUnit 2 test output
* Tracing support built on top of generic logging
* HTTP Logging for OWIN-based servers

## Learn More

The [[Architecture]] page provides concepts, definitions, and an architectural overview of LogJam.

The QuickStart pages provide instruction on getting up to speed with LogJam quickly:
- [[Library QuickStart]]
- [[Console Application QuickStart]]
- [[OWIN + Web API QuickStart]]
- [[XUnit 2 QuickStart]]

## Installation

LogJam is provided as a NuGet package. Within Visual Studio, it can be installed using:

    Install-Package (-pre) logjam

Use the `-pre` switch to install prerelease builds of LogJam.

## License

**LogJam** is Open Source software, is free to use, and is licensed under the [Apache 2.0 License](http://logjam2.github.com/logjam/LICENSE.txt).