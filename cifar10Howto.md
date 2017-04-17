[[back to Home|Home]]


# How to use the Cifar-10 dataset and why


 The CIFAR-10 and CIFAR-100 are labeled subsets of the 80 million tiny images 
 dataset. They were collected by Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton.
 visit: https://www.cs.toronto.edu/~kriz/cifar.html

The CIFAR-10 dataset consists of 60000 32x32 colour images in 10 classes, with
6000 images per class. There are 50000 training images and 10000 test images.
The dataset is divided into five training batches and one test batch, each with 
10000 images. The test batch contains exactly 1000 randomly-selected images from 
each class. The training batches contain the remaining images in random order, 
but some training batches may contain more images from one class than another. 
Between them, the training batches contain exactly 5000 images from each class. 

Cifar10Utils is intended to deal with de binary version of CIFAR-10, downloaded 
from https://www.cs.toronto.edu/~kriz/cifar.html.

The binary version contains the files data_batch_1.bin, data_batch_2.bin, ..., 
data_batch_5.bin, as well as test_batch.bin. Each of these files is formatted 
as follows:

<1 x label><3072 x pixel> ...

<1 x label><3072 x pixel>

In other words, the first byte is the label of the first image, which is a number 
in the range 0-9. The next 3072 bytes are the values of the pixels of the image. 
The first 1024 bytes are the red channel values, the next 1024 the green, and 
the final 1024 the blue. The values are stored in row-major order, so the first 
32 bytes are the red channel values of the first row of the image.

Each file contains 10000 such 3073-byte "rows" of images, although there is nothing 
delimiting the rows. Therefore each file should be exactly 30730000 bytes long. 

There is another file, called batches.meta.txt. This is an ASCII file that maps 
numeric labels in the range 0-9 to meaningful class names. It is merely a list 
of the 10 class names, one per row. The class name on row i corresponds to numeric 
label i.


[[back to Home|Home]]
