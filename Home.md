Code Snippets Various Data Pipeline, Model Training and Predictions

To load image and run it through model prediction

```python
from tensorflow.keras.preprocessing.image import load_img
from tensorflow.keras.preprocessing import image
# load the image
img = load_img('t-shirt.jpg', target_size=(28,28)).convert('L')
# report details about the image
print(type(img))
print(img.format)
print(img.mode)
print(img.size)
# show the image

img.show()

x = image.img_to_array(img)
x = x / 255.0

x = x.reshape(1,28,28,1)
print(type(x), x.shape)


model.predict(x)
```