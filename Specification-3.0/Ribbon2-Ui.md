**Table of contents**

[[_TOC_]]

## General

Ui unit serves as basic web interface for Ribbon2 system. It bases on Payara Micro application server and works as Java EE application. This unit doesn't store any data in DB and uses only REST API on Gateway unit.

## User area

Normal user should be able to browse tree of directories along with messages (if user has accroding permissions). This section also should allow user to create and edit structure of directories.

## Admin area

Admin console provides basic admin UI with access to editing user/groups and viewing alerts from the system.

## Config

To connect UI to the gateway use param `GATEWAY_URL` with gateway url as value (including port).

