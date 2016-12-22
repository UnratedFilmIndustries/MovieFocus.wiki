If you have read and understood the [page introducing you to the basic usage](Basic Usage) of MovieFocus, you have probably already seen that the focus settings sidebar, which you can open by pressing `C`, contains a lot more than just the activation checkbox. Below that very checkbox, there lie the wonders of the focus configuration dropdown menu:

![Focus configuration dropdown menu in focus settings screen](https://cloud.githubusercontent.com/assets/2351649/21410085/7ce1d498-c7de-11e6-86dd-bfbe51df354e.png)

In that menu, you can choose one of the following available focus configurations. Each configuration has its individual method for determining the focal depth. By selecting and configuring a focus configuration, you essentially tell MovieFocus what should be focused in what way. Take a look at the following sections for a detailed breakdown of each of the configurations' behaviors.

Conf: _Fixed Focal Depth_
=========================

The first configuration is by far the simplest one. You just tell MovieFocus at which distance objects must lie relative to the camera plane so that they are perfectly sharp. That means that you just set the focal depth to a fixed value:

![Fixed Focal Depth text field](https://cloud.githubusercontent.com/assets/2351649/21410094/8c56a9ee-c7de-11e6-9365-f4e305358110.png)

Notice how the front of the tall grass block in the foreground is in focus, while the back of that same block — and the entire background — is out of focus.

You can actually adjust the fixed focal depth while filming by simply turning the mouse wheel.

Tracking Focus
==============

Before we get any deeper into the tracking focus mechanisms, let's talk about tracking focus in general. It basically means that you select some kind of object that should be in focus, and MovieFocus makes sure that that very object is always perfectly sharp. For example, you could use tracking focus to keep the protagonist of a scene in focus at all times.

The following picture depicts the effect of tracking focus on a block. You can see that the tall grass block is always in focus, no matter where the camera is placed:

![Tracking focus demonstration](https://cloud.githubusercontent.com/assets/2351649/21326520/56933ac0-c62b-11e6-92f0-9bc2faf72f83.png)

Envspheres
----------

Say you want to track focus on a point `X` in your world. The first way that comes to mind in order to do that is to adjust the focal distance so that it is equal to the distance between `X` and the camera:

![Tracked focal distance without envsphere](https://cdn.rawgit.com/LoadingByte/b87a21704d97be16c16820a7d93c2916/raw/15fc3a76a14297c638b478e5fbd666618112d2e0/%2520Auxiliary~UnratedFilmIndustries~MovieFocus~Tracked%2520focal%2520distance%2520without%2520envsphere.svg)

Imagine what happens if the target is the center of a block. Our camera would always focus on the center, which isn't even visible since it's _the center_. It would however not focus on the surface of the block, which is the behavior we actually want. But don't panic, envspheres come to the rescue!

An envspheres basically is a virtual sphere around the target. Its radius can be freely configured. In case the radius is 0, the behavior is the same as with no envsphere. If the radius is greater than zero however, the camera will focus on the point on the envsphere which is nearest to the camera, just like this:

![Tracked focal distance with envsphere at camera position 1](https://cdn.rawgit.com/LoadingByte/0ee6ae94ecf1254613c468e879bc3d3e/raw/a38e611262d7a9f43452d17a968502197d785c76/%2520Auxiliary~UnratedFilmIndustries~MovieFocus~Tracked%2520focal%2520distance%2520with%2520envsphere%2520at%2520camera%2520position%25201.svg)

When you move the camera, the focused point will stay on the envsphere, and it'll always be the point that's nearest to the camera:

![Tracked focal distance with envsphere at camera position 2](https://cdn.rawgit.com/LoadingByte/4c3689565069ea7496d31032e23b6cab/raw/cae7b662f406f59302378e063a966774448b3351/%2520Auxiliary~UnratedFilmIndustries~MovieFocus~Tracked%2520focal%2520distance%2520with%2520envsphere%2520at%2520camera%2520position%25202.svg)

When you configure the radius just right, you can approximately focus on the surface of a block, even a smaller block like a fence, the eyes of a person and so on. In the following example, the goal is to focus on a sunflower:

![Envsphere demonstration](https://cloud.githubusercontent.com/assets/2351649/21390218/0d6fe86e-c786-11e6-820d-289d47fed759.png)

In the left picture, the envsphere radius is set to be way too large. As you can see, the sunflower is totally out of focus, since the focused point — the little yellow dot on the orange envsphere — does not lie on the sunflower at all. Contrary to that, the smaller envsphere radius in the right picture leads to the point of focus lying approximately on the surface of the sunflower, meaning that the flower is in focus now.

Conf: _Focus on Point_
----------------------

As the name suggests, this focus configuration allows you to focus on a fixed point inside your world. You could focus on a block, a fence post, a sunflower, anything that's static and doesn't move.

When you first select the _Focus on Point_ configuration through the dropdown menu, the focused point is set to (0|0|0). You probably want to focus on a certain block, so in order to get a rough estimate, you can use the `Select Block` button. Just click it, exit the GUI and right-click a block, and its coordinates will be loaded right into the focused point coordinate fields!

![Focus on Point: Select Block button](https://cloud.githubusercontent.com/assets/2351649/21409704/f02234b4-c7db-11e6-831d-c158aaacba82.png)

The loaded coordinates are rough however, and in the case of this flower, they don't really describe where we want the focus to lie very well. In order to fix that, we need to tweak both the object center coordinates and the envsphere radius so that they fit the flower:

![Focus on Point: Raw block selection](https://cloud.githubusercontent.com/assets/2351649/21409761/4f7413f6-c7dc-11e6-8d33-37758d836d83.png)
![Focus on Point: Tweaked block selection](https://cloud.githubusercontent.com/assets/2351649/21409762/516588a2-c7dc-11e6-80c0-df60d33b7713.png)

Now that the envsphere seems to be in the right place, let's try making a nice shot of your newly focused flower:

![Focusing on a flower](https://cloud.githubusercontent.com/assets/2351649/21409787/951d30b8-c7dc-11e6-9e66-88ac7782c6e0.png)