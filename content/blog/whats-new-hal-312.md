---
title: "What is new in HAL 3.1.2"
date: 2019-02-14T08:30:25+02:00
description: "What are the new and noteworthy features of HAL 3.1.2 as part of WildFly 16."
tags:
- runtime
- domain
- configuration
---

[HAL 3.1.2](https://hal.github.io/releases/) is released and packaged as part of [WildFly 16](https://wildfly.org/downloads/) (which is currently a candidate release, with the final release coming soon).

HAL 3.1.2 brings many new features, bug fixes and enhancements. Check out the [release notes](https://hal.github.io/releases/) for all changes since HAL 3.0.6, which is the version packaged in WildFly 14 and 15.

The new and noteworthy features are:

* Support socket log handler
* Show logs from logging-profile in log viewer
* Display microprofile health checks
* Expose CA management operations for key-store and certificate-authority-account
* Enhance the SSL Wizard to add support for Let's Encrypt CA
* Support runtime operations for messaging servers
* Add support for remote ActiveMQ server
* Display the open network ports
* Show active management operation from hosts and servers in a central place
* Show unresponsive controller better
* Basic support for MicroProfile Metrics and Config

If you find any problem, bug or have a suggestion on how to improve HAL, please [open an issue or contact us](/documentation/contribute/).

## Support socket log handler

The socket handler allows writing logs to a remote socket server. It is located in the `Handler` menu of the `Logging` subsystem.

{{< screenshot src="/img/blog/whats-new-3.1.2/socket-handler-nav.png" >}}

Before adding a new socket handler, you should create a socket binding that points to where the remote socket server is listening. In this sample, the remote server is identified by `socket_handler1` socket binding. 

{{< screenshot src="/img/blog/whats-new-3.1.2/socket-handler-add.png" >}}

Then to use this log handler, add your log category and set this handler for it.



## Show logs from logging-profile in log viewer

WildFly logging allows you to completely separate logging between deployed applications by using logging profiles. If the application uses different logging categories, the logging profile catches all log statements.

You can configure a logging profile to write to a subdirectory of the default logging directory `jboss.server.log.dir`. HAL then displays log files from file handlers of logging profiles too.

In this sample, the `helloworld.log` is the log file from `helloworld` logging profile.

{{< screenshot src="/img/blog/whats-new-3.1.2/logging-profile-1.png" >}}

The preview pane.

{{< screenshot src="/img/blog/whats-new-3.1.2/logging-profile-2.png" >}}

## Display microprofile health checks

If your MicroProfile application makes use of health checks, then HAL displays them.

The preview pane shows the main outcome of the health check and the first 10 checks. Also, you can refresh the preview pane.

{{< screenshot src="/img/blog/whats-new-3.1.2/mp-health-preview.png" >}}

If there are more than 10 checks, you can open a more detailed view.

{{< screenshot src="/img/blog/whats-new-3.1.2/mp-health-view.png" >}}


## Expose CA management operations for key-store and certificate-authority-account

Recently WildFly added support for management of certificates issued by [LetsEncrypt](https://letsencrypt.org/). This support allows WildFly to enable SSL on an https-listener or the management interface, so you don't have to handle the manual process; let WildFly do it for you.

In the Certificate Authority Account section you can manage the account details. At this moment the only provider is **LetsEncrypt**.

{{< screenshot src="/img/blog/whats-new-3.1.2/caa-ops.png" >}}

In the Key Store view, the list of available actions.

{{< screenshot src="/img/blog/whats-new-3.1.2/keystore-ops.png" >}}

There is an operation to `Obtain` a certificate from a `Certificate Authority Account`.

{{< screenshot src="/img/blog/whats-new-3.1.2/keystore-obtain.png" >}}

You can also check the certificate details:

{{< screenshot src="/img/blog/whats-new-3.1.2/keystore-details.png" >}}



## Enhance the SSL Wizard to add support for Let's Encrypt CA

There is a wizard to help users to enable SSL on an https-listener or the management console.

The wizard was enhanced to allow an option to obtain the certificate from **LetsEncrypt** 

{{< screenshot src="/img/blog/whats-new-3.1.2/ssl-enable-letsenc.png" >}}


## Support runtime operations for messaging servers

For messaging servers, there are two options: **Force Failover** and **Reset**.

{{< screenshot src="/img/blog/whats-new-3.1.2/msg-monitor-server.png" >}}

A more detailed view of the runtime management of a running messaging server. There are options to:

* Monitor connections to an embedded ActiveMQ server
* The count of sessions from each connection
* The sessions and consumers of each connection
* Close connections for an IP address or user
* List of consumers, producers, connectors and roles
* List of ongoing transactions where the admin user can commit or rollback

{{< screenshot src="/img/blog/whats-new-3.1.2/msg-monitor-view.png" >}}



## Add support for remote ActiveMQ server

If there is a need to use a remote ActiveMQ server, it can be managed in the `Remote ActiveMQ Server` section.

{{< screenshot src="/img/blog/whats-new-3.1.2/msg-remote-mq.png" >}}

Allowed settings:

* Connectors
* Discovery Group
* Connection Factory
* Pooled Connection Factory
* External JMS Queue
* External JMS Topic

{{< screenshot src="/img/blog/whats-new-3.1.2/msg-external-jms.png" >}}


## Display the open network ports

Sometimes it is useful to know which ports are open and listening. Navigate to the `Runtime -> Server` and the open ports are displayed in the preview pane.

It shows the service name and the correct bound port.

{{< screenshot src="/img/blog/whats-new-3.1.2/open-ports.png" >}}


## Show active management operation from hosts and servers in a central place

The [management operations](/blog/management-operations/) view in domain mode used to display information per host controller only. The user had to open each host controller, and the management operations of individual servers were not displayed at all, which was a bit unproductive.

We enhanced this view so that the management operations from host controllers and servers are aggregated and displayed in one place in domain mode. Navigate to `Runtime` and click on `Management Operations` item.

{{< screenshot src="/img/blog/whats-new-3.1.2/mo-column-domain.png" >}}

A sample view. There is a specific blog post about the [management operations](/blog/management-operations/) feature.

{{< screenshot src="/img/blog/whats-new-3.1.2/mo-view.png" >}}


## Show unresponsive controller better

There is automatic notification in the header if there is an ongoing non-progressing operation that may be slowing the server down.

{{< screenshot src="/img/blog/whats-new-3.1.2/mo-notification.png" >}}

If the user clicks on the top notification, it will open the management operations view.

The automatic notification is configurable in the settings dialog.

## Basic support for MicroProfile Metrics and Config

There is basic support for the MicroProfile Config and Metrics specifications.

It is available in the `Configuration` menu.


{{< screenshot src="/img/blog/whats-new-3.1.2/mp-config-metrics.png" >}}

The MicroProfile Configuration view.

{{< screenshot src="/img/blog/whats-new-3.1.2/mp-config.png" >}}

The MicroProfile Metrics view.

{{< screenshot src="/img/blog/whats-new-3.1.2/mp-metrics.png" >}}

