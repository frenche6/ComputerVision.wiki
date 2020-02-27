Computer Vision

After talking through what we wanted to do, we started down the path of looking into [Microsoft Azure Computer Vision](https://azure.microsoft.com/en-us/services/cognitive-services/computer-vision/).

The Azure Computer Vision service is pretty interesting on its own. To summarize it, you can upload an image and it attempts to identify objects and adds identifying tags to various items in the image. With every object recognition, and tag, a level of confidence is displayed as well. Out of the box, the tool is effective because Microsoft claims that it can identify more than 10,000 types of different objects.

Upon first glance, this seemed exactly like the tool we were looking for. Upload an image, get back number of objects. Perfect! Until we actually started using it. After uploading countless images (taken from us or from the internet), the service very rarely identified a soda can. On the best of test cases, in a perfect environment, the soda cans would all be identified as objects. However, the object "Soda Can", "Coca-Cola", "Diet Coke", etc.. don't seem to be an object type that Microsoft identifies. There is a single generic object that Microsoft uses, and that is "Tin Can".

Combining the difficulty of identifying objects, and a lack of identifying anything past a "Tin Can", we are starting to hit a dead end on the Microsoft Azure Computer Vision. 

