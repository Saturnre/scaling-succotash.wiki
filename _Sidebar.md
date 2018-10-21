****Algorithmia
Algorithms
Pricing
Blog
Image Tagging

{
 "tags":[
   {
    "class":"snowplow,snowplough"
    "confidence":0.068754352622918472
    },
    {
     "class":"bannister,vbanister,balustrade,balusters,
handrail",
  "confidence":0.03016361966729164
  },
  {
   "class":"schipperke",
   "confidence":0.02738839574158192
  } 
 ]
}




https://demos.algorithmia.com/image-tagger/public/images/modelcar.jpg
     





Quickly Identify Features and Automatically Tag Images
Our state-of-the-art deep learning models can dentify features in images, but different models produce slightly different results. We host a variety of different implementations, so you can pick the one(s) which work best for you!

The IllustrationTagger and InceptionNet microservices are just two of the many cloud-scaled CNN deep-learning models





















import Algorithmia

image = "_IMAGE_URL_"
client = Algorithmia.client("_API_KEY_")

tagger1 = client.algo("deeplearning/IllustrationTagger/0.2.5")
tagger2 = client.algo("deeplearning/InceptionNet/1.0.3")

print "IllustrationTagger:", tagger1.pipe({"image": image})
print "InceptionNet:", tagger2.pipe(image)
SAMPLE OUTPUT

IllustrationTagger:
{
  "rating": [
    {"safe": 0.9961}
  ],
  "general": [
    {"no humans": 0.7062},
    {"monochrome": 0.6084}
  ]
}

InceptionNet:
{
  "tags": [
    {
      "class": "cliff, drop, drop-off",
      "confidence": 0.4765
    },
    {
      "class": "alp",
      "confidence": 0.1755
    }
  ]
}
Join the thousands of developers already building intelligent apps
Get 10,000 additional credits when you sign up using the code "imagetags"

Algorithms as a Microservice
Leverage an ever-growing library of more than 2,800 algorithmic microservices via an intuitive API. We provide the tools and manage the cloud infrastructure needed to run it at scale.

Web Services for Business Logic
Instantly deploy your backend code as an API for public or private consumption. Every algorithm runs as it's own microservice, making each composable, interoperable, and secure.

Hosted Trained Models
Have a trained machine learning or deep learning model? Turn it into a serverless microservices in minutes. We'll show you how to get started for free, and scale with ease.

Copyright© 2017-2045 Saturem Android Blockchain Algorithm
All Rights Reserved.
