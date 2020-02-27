Let's start with the good and the bad of what led us here. We spent a few days researching the Microsoft Azure Computer Vision service, and found it to be powerful, but ultimately ineffective at what we actually wanted.

**The Good**

* Learned more about the process of object recognition, inside and outside of the Microsoft platform.
* Able to more accurately define what would constitute a successful image analysis.
* Able to more accurately define what would constitute a unsuccessful image analysis. Which is just as important!
* Found the tool that we were actually looking for!

**The Bad**

* Spent quite a few days on trying to figure out if this was the right tool for the job
* After finding out that this tool wouldn't work, tried to still apply it to images. This was a big issue, because this should have been the cut off point, and additional research on other tools should have started.

**The next step**

So, after spending a bit of time on the incorrect tool's documentation, we managed to actually find a buried reference to the correct tool. 

***

**Begin Rant**

It should not have been this difficult to find the Custom Vision page. There should be plenty of references on the Computer Vision page that talk about "Need something to fit your scenario? Check out the Custom Vision page for more information.". We are not trying to solve for Microsoft's marketing, so we won't go to far down that rabbit hole.

**End Rant**

***


In comes [Microsoft Azure Custom Computer Vision](https://azure.microsoft.com/en-us/services/cognitive-services/custom-vision-service/).

The overview page outlines the Custom Computer Vision service as... "An AI service and end-to-end platform for applying computer vision to your specific scenario". Yes Please!

After reading through the overview page, we were able to start a Custom Vision project. The interface was pretty straight forward, and walked us through the steps we needed to perform to train a custom model. Using the Custom Vision project, the steps were
1. Take pictures of soda cans.
2. Upload pictures of soda cans to Custom Vision project (minimum of 25 per object).
3. Go through each image and manually identify objects with tags. This takes about 10 seconds per image.
4. Execute training on images uploaded.

We uploaded roughly 50 images, and the training took a bit over 25 minutes to complete. Afterwards, a graph was output showing the precision and performance of each tag that we identified.

**Next Steps**

The next thing that we need to do is upload much more than 50 images. The next step is probably something closer to 150-200 images of soda cans, because the more images uploaded, the higher degree of confidence of object detection.