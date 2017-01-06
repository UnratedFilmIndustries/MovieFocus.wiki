If you have read and understood the [page introducing you to the basic usage](Focus Flow) of MovieFocus, you should be familiar with the concept of focus flow entries. Each focus flow entry has a focus configuration which defines how that entry should pull focus. There are different types of configurations, and each of them has its individual method for determining the focal depth. By selecting and configuring a focus configuration, you essentially tell MovieFocus what should be focused in which way. Take a look at the following sections for a detailed breakdown of each of the configurations' behaviors.

Conf: _Fixed Focal Depth_
=========================

The first configuration is by far the simplest one. You just tell MovieFocus at which distance objects must lie relative to the camera plane so that they are perfectly sharp. That means that you just set the focal depth to a fixed value:

![Fixed focal depth text field](https://cloud.githubusercontent.com/assets/2351649/21569245/6d53ddbc-cebb-11e6-8924-f6e8a07a4db1.gif)

Notice how when set to a small focal depth, the front of the tall grass block in the foreground is in focus, while the back of that same block — and the entire background — is out of focus. When the focal depth is changed to a larger value, the effect reverses.

Note that you can actually adjust the fixed focal depth while filming by simply turning the mouse wheel.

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

When you create a new _Focus on Point_ configuration, the focused point is initially set to (0|0|0). You probably want to focus on a certain block, so in order to get a rough estimate, you can use the `Select Block` button. Just click it, right-click a block, and its coordinates will be loaded right into the focused point coordinate fields!

![Focus on Point: Block selection](https://cloud.githubusercontent.com/assets/2351649/21569474/62bac986-cebd-11e6-8350-e02ea0d53355.gif)

The loaded coordinates are rough however, and in the case of this flower, they don't really describe where we want the focus to lie very well. In order to fix that, we need to tweak both the object center coordinates and the envsphere radius so that they fit the flower. The gizmo which is displayed in the center of the screen shows you the different axes (red stands for `X`, green for `Y` and blue for `Z`) so that you don't have to try and randomly put in values to find out.

![Focus on Point: Tweaking the block selection](https://cloud.githubusercontent.com/assets/2351649/21569767/2168e5a0-cec0-11e6-8007-80560da938c3.gif)

Now that the envsphere seems to be in the right place, let's try making a nice shot of your newly focused flower:

![Focusing on a flower](https://cloud.githubusercontent.com/assets/2351649/21409787/951d30b8-c7dc-11e6-9e66-88ac7782c6e0.png)

Conf: _Focus on Entity_
-----------------------

In contrast to the previous _Focus on Point_ configuration which only tracks static objects, this one follows an entity around and makes sure it's always in focus and as sharp as you can get it to be.

When you create a new _Focus on Entity_ configuration, it doesn't focus any entity initially. You can however use the `Select Entity` button to tell the focus configuration which entity should be tracked. Just click it, right-click an entity, and it will be loaded right into your focus configuration!

![Focus on Entity: Entity selection](https://cloud.githubusercontent.com/assets/2351649/21730542/77f6d27a-d450-11e6-94e6-a53c077d5c97.gif)

By default, the envsphere radius is set to `0.5`. For the villager however, we have to adjust it slightly in order to focus on the villager's eyes and not the air in front of him:

![Focus on Entity: Tweaking the envsphere](https://cloud.githubusercontent.com/assets/2351649/21730548/7d60d922-d450-11e6-9050-5fe7da48a2b0.gif)

Now that the envsphere seems to be in the right place, let's try making a nice shot of your newly focused villager:

![Focusing on a villager](https://cloud.githubusercontent.com/assets/2351649/21730549/81435f56-d450-11e6-8c9c-f786344a95ac.png)