Our application is mainly focused to generate a suitable caption of an image uploaded in the application. 
Here user can upload image which will be then stored on Google Datastore. Then we will analyze the 
image by using google cloud vision API which will then generate related tokens to describe the uploaded 
image by user.

The application's flow is as follows: initially, the user can upload or grab a photo from Facebook; the 
photo uploaded will be displayed on the page, and then Google Computer Vision API will analyze the 
uploaded picture. Now this analysis will display the objects present in the image. For example, if user 
uploads image of ‘Sunset’ then we are expecting to get general description of objects like sun, birds, 
mountains which will be there in an image.

After getting these tokens from image, we will then insert that into a specified template to create a 
related caption for uploaded image. We will be creating these templates manually. Now as an output we 
will be displaying the caption for uploaded image from Facebook.