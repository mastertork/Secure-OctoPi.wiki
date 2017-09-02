## Introduction

Many 3D printing enthusiasts turn to the open source software [Octoprint](http://octoprint.org/) to run their 3D printer so they do not have to dedicate an entire computer to run thier printer. Octoprint convieniently comes with its own Raspberry Pi ready image called [Octopi](http://octoprint.org/download/).  Of course once Octopi is set up the typical next thought is that you would like to be able to access your Octopi from wherever you are over the internet.  The Octoprint FAQ section warns that it [does not have sufficient security](https://github.com/foosel/OctoPrint/wiki/FAQ#i-want-to-access-my-octoprint-installation-from-the-internet-but-i-only-want-people-i-know-to-be-able-to-see-anything) to be pointed internet facing by itself.  Octoprint instead recommends that you use HAProxy as a reverse proxy to provide authentication and security for Octoprint.  In this [tutorial](https://github.com/mastertork/Secure-OctoPi/wiki/Secure-OctoPi-Wiki) I will show you how to configure HAProxy to be a bit more secure than most tutorials you will find on the web.

**Next Step: [Getting Started](https://github.com/mastertork/Secure-OctoPi/wiki/Getting-Started)**



## Table of Contents
* [Home](https://github.com/mastertork/Secure-OctoPi/wiki)
* [Getting Started](https://github.com/mastertork/Secure-OctoPi/wiki/Getting-Started)
* [Configuring HAProxy](https://github.com/mastertork/Secure-OctoPi/wiki/Configuring-HAProxy)
* [Setup Port Forwarding](https://github.com/mastertork/Secure-OctoPi/wiki/Port-Forwarding)
* [Accessing from the Web](https://github.com/mastertork/Secure-OctoPi/wiki/Accessing-from-the-Web)