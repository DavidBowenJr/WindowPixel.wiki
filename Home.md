This project is just for fun.
It just some things for me to play with.
Trying to incorporate some things here and there.
Play with some class modeling and stuff such as that.
Play with some Microsoft Directx that doesn't require GPU hardware and such.
A little on DirectInput. Basic Joystick support for at least one device for now.
Can't do a whole lot for backward compatibility on JoySticks ext.
I can only use stuff that windows can find the drivers for.
Some older hardware may need the use of  USB converters and such.
Things like Rockfire USB Nest or something similar.
I do not have support for ForceFeedBack devices since. since I don't have any way to get drivers in.
But at least we can do common support. for our joystick device.

Played around with window Device Context just a little and some simple things like Creating a bitmap.
Not a lot of luck on rendering the blitters at the same time probably because of The Device Context caching or maybe a subtle error.
With Direct Sound I would refer to hand made hero. and other articles on the net.
I have basically an older app and another that suppose to run midi.
Don't know a lot about either. And it is a subject in its on Right.
But at least I have some function. and it's great on one the other not so much.
But it can be fine-tuned.
But it can be practical at times.
The InputClass is Borrowed there isn't much to it. other that it came with Mouse and Keyboard support.
I have added just a little more to the class. 
There is plenty more that can be done for this class which should be fairly trivial.
But the main thing is to try and Keep Things Simple Simply.

This project is by no means insurmountable. It contains a few subtle runtime errors that could happen.
Like what happens when a USB device becomes detached and we poll or acquire for that particular device.
What can we do if this is so?
And Many Many other things. Things like boolean out blocks that aren't allowed to run ext...
For example: if we don't have a mouse we should not allow the functions to do very much.
 But go on as if they were there without making modifications to the data.

Added some sound from other tuts
DX9 had several diff lib versions 2004 ext.
Did an experiment with the input of keyboards not much luck but was just a test.
Todo should do some simple tests so users can ignore them if they don't have a device.
like a joystick but that should be very simple.
The Direct Sound module needs work. Lots to study to make them really useful.
It is useful as it is. But we would like more dynamic on correcting the bit rates.
Old school ds anyhow.






