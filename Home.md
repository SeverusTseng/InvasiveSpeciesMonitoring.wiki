# Invasive Species Monitoring
## Team Info
Ruolan Zeng, Baijun Zhu
## Question Description
Tangles of kudzu overwhelm trees in Georgia while cane toads threaten habitats in over a dozen countries worldwide. These are just two invasive species of many which can have damaging effects on the environment, the economy, and even human health. Despite the widespread impact, efforts to track the location and spread of invasive species are so costly that they’re difficult to undertake at scale. Currently, ecosystem and plant distribution monitoring depend on expert knowledge. Trained scientists visit designated areas and take note of the species inhabiting them. Using such a highly qualified workforce is expensive, time inefficient, and insufficient since humans cannot cover large areas when sampling.

Because scientists cannot sample a large quantity of areas, some machine learning algorithms are used in order to predict the presence or absence of invasive species in areas that have not been sampled. The accuracy of this approach is far from optimal, but still contributes to approaches to solving ecological problems. Techniques from computer vision alongside other current technologies like aerial imaging can make invasive species monitoring cheaper, faster, and more reliable.
## Our Plan
Develop algorithms to more accurately identify whether images of forests and foliage contain invasive hydrangea or not.
## Source of Data and Lable
Training pictures and the labels providers: Christian Requena Mesa, Thore Engel, Amrita Menon, Emma Bradley. The data set contains pictures taken in a Brazilian national forest. In some of the pictures there is Hydrangea, a beautiful invasive species original of Asia.
### File descriptions
* train.7z - the training set (contains 2295 images).
* train_labels.csv - the correct labels for the training set.
* test.7z - the testing set (contains 1531 images), ready to be labeled.
* sample_submission.csv - a sample submission file in the correct format.
### Data fields
name - the name of the sample picture file (numbers)
invasive - the probability of the picture containing an invasive species. A probability of 1 means the species is present.
## Proposed approach
Build and train CNN model architecture in TensorFlow backend.
## Progress Update
1. Import Labels.
2. Separate Images according to their labels. Move them to either class folder yes/ or no/(containing or not invasive species in the image).
3. Divide the entire training dataset into training(yes/1063 images, no/652 images) and validation datasets(yes/287 images, no/197 images), training:validation = 75:25.
4. Use the Keras ResNet50 model with weights without top, and add an untrained DNN on top.
5. Achieve validation accuracy 0.9855, testing accuracy 0.98832. 