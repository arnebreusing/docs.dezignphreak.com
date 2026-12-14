# RigtFill

Just like a RigtSource the RigtFill can be any After Effects layer with a bounding box. The RigtFill tries to fill out the area of its parent. Combined with a regular RigtRect as an alpha mask, the RigtFill is a perfect companion for responsive animations.

{% hint style="info" %}
The RigtFill can also be parented to any other layer (besides camera and audio layers). It allways fills out the space of its parent layer.
{% endhint %}

The difference to a RigtSource is the option to constrain the proportions while beeing scaled.

![](../../.gitbook/assets/rigtrect_rigtfillfx.jpg)

### Maximize

While this option is activated, the RigtFill layer covers the whole area of its parent layer. When deactivated the RigtFill stays within this area.&#x20;

To cover the whole area of the parent layer while staying within the bounding box, you can deactivate the maximize option and add a motion tile effect to enlarge the fill.

{% hint style="warning" %}
You can still modify the size of the RigtFill layer even if the scale property has an expression applied.
{% endhint %}

### Adapt Proportions

If you decide that you don't want to keep the proportions after you have succesfully set up and animated your RigtFill simply activate the "Adapt proportions" option and the RigtFill acts comparable like a RigtSource.

### Anchor Point

Reposition the anchor point to left _(X -100%)_, right _(X +100%)_, top _(Y -100%)_ or bottom _(Y +100%)_ to scale the RigtFill from this point.
