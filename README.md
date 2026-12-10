Motivation: Teaching a Robot to See the Parts in a Bin

Picture a warehouse robot staring down into a bin of mixed items. Before it can pick
anything up, it has to answer two questions: **what** is in the bin, and **exactly
where** is each item? Amazon thought this was hard enough that from 2015 to 2017 it
ran an international competition, the Amazon Picking Challenge, just for this problem.

Computer vision has tackled questions like these in roughly three eras. Classical CV
used hand-designed rules: find the edges, threshold the brightness, trace the
outlines. Deep learning replaced the hand-written rules with a neural network that
**learns** what objects look like from thousands of labelled photos. In 2016 the
**YOLO** ("You Only Look Once") detector showed that a single network could find and
label every object in an image in one pass, fast enough for live video. The version
you will use, **YOLOv8**, is a descendant of that idea.

In this mini-project you will run YOLOv8 yourself, look inside its output, and then
put it head-to-head with a classical pipeline you build by hand. Neither one wins
everywhere, and figuring out *why* is the point of the assignment.
