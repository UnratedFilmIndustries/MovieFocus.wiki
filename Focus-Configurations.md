If you have read and understand the [page introducing you to the basic usage](Basic Usage) of MovieFocus, you have probably already seen that the focus settings sidebar (reminder: open with `C`) contains a lot more than just the activation checkbox. Below the checkbox, there's a focus configuration dropdown menu:

![Focus configuration dropdown menu in focus settings screen](https://cloud.githubusercontent.com/assets/2351649/21315988/025f2710-c5ff-11e6-9790-0b5af524e6be.png)

There, you can choose one of the following available focus configurations. Each configuration has its individual method for determining the focal depth. By selecting and configuring a focus configuration, you essentially tell MovieFocus what should be focused in which way. Take a look at the following sections for a detailed breakdown of each of the configurations' behaviors.

Fixed Focal Depth
=================

The first configuration is by far the simplest one. You just tell MovieFocus at which distance objects must lie relative to the camera plane so that they are perfectly sharp. That means that you just set the focal depth to a fixed value:

![Fixed Focal Depth text field](https://cloud.githubusercontent.com/assets/2351649/21319691/88b835cc-c60e-11e6-944d-6a15f4bca794.png)

Notice how the front of the tall grass block in the foreground is in focus, while the back of that same block — and the entire background — is out of focus.

Tracking Focus
==============

This basically means that you select some kind of object that should be in focus, and MovieFocus makes sure that that very object is always perfectly sharp. For example, you could use tracking focus to keep the protagonist of a scene in focus at all times.

The following picture depicts the effect of tracking focus on a block. You can see that the tall grass block is always in focus, no matter where the camera is placed:

![Tracking focus demonstration](https://cloud.githubusercontent.com/assets/2351649/21326520/56933ac0-c62b-11e6-92f0-9bc2faf72f83.png)