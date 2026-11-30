<h2>TensorFlow-FlexUNet-Image-Segmentation-Colon-Cancer-CT (2026/11/30)</h2>
Sarah T. Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b>Colon-Cancer-CT </b>
 based on
our <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">TensorFlowFlexUNet Model</a>
 (<b>TensorFlow Flexible UNet Image Segmentation Model for Multiclass</b>) and a 512x512-pixel PNG 
<a href="https://drive.google.com/file/d/1MVqe-0o-2n3U6KIVAIrE7G3Ea0Dyr161/view?usp=sharing">
<b>Colon-Cancer-CT-ImageMask-Dataset.zip
</b>
</a>
which was derived by us from the following dataset:<br><br>
Task 10: Colon Cancer in 
<a href=" http://medicaldecathlon.com/">
Medical Segmentation Decathlon</a>
<br><br>
<hr>
<b>Actual Image Segmentation for Colon-Cancer-CT Images of 512x512 pixels</b><br>
As shown below, the inferred masks resemble the ground-truth masks. <br>
<br>
<table>
<tr>
<th width="320" height="auto">Input: image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/images/10004_39.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/masks/10004_39.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test_output/10004_39.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/images/10016_18.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/masks/10016_18.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test_output/10016_18.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/images/10078_33.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/masks/10078_33.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test_output/10078_33.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>1. Dataset Citation</h3>
The dataset used here was derived from the following:<br><br>
Task 10: Colon Cancer in 
<a href=" http://medicaldecathlon.com/">
Medical Segmentation Decathlon</a>
<br><br>
For more information, please refer to 
<a href="https://github.com/openmedlab/Awesome-Medical-Dataset/blob/main/resources/MSD_Colon_Cancer.md">
MSD Colon Cancer</a>
<br><br>
The following explanation was taken the website above.
<br><br>
<b>Dataset Information</b><br>
The MSD Colon Cancer dataset is Task 10 in the Medical Segmentation Decathlon (MSD), aiming to segment colon tumors from CT images. MSD selected this dataset due to the challenges posed by the heterogeneous appearance of the tumors and the difficulty of annotation. The dataset comprises venous phase CT scans of 190 patients undergoing surgery for primary colon cancer, divided into 126 training cases and 64 test cases by the officials. Test results can be submitted on the official website for evaluation.
<br><br>
Primary colon cancer is a malignancy originating from the epithelial cells of the colon mucosa and is one of the most common cancers worldwide. Such tumors are typically caused by a combination of genetic factors, environmental influences, and lifestyle choices, and can lead to clinical symptoms like bowel obstruction and bleeding. On CT images, primary colon cancer may appear as localized thickening of the colon wall, irregular texture, or abnormal invasion of adjacent tissues. Diagnosis usually involves a combination of clinical presentation, radiographic examination, and histopathological findings. Treatment varies based on the stage and location of the tumor and may include surgical resection, chemotherapy, radiotherapy, or targeted therapy. Surgical resection is often the preferred treatment for primary colon cancer, and CT scans play a critical role in determining the precise location of the tumor, assessing the presence of distant metastases, and evaluating the effectiveness of treatment.
<br>
<br>
<b>Citation</b><br>
<pre>
@article{antonelli2022medical,
  title={The Medical Segmentation Decathlon},
  author={Antonelli, Michela and Reinke, Annika and Bakas, Spyridon and others},
  journal={Nature Communications},
  year={2022}, 
  doi={10.1038/s41467-022-30695-9}
}
</pre>
<pre>
@misc{simpson2019large,
      title={A large annotated medical image dataset for the development and evaluation of segmentation algorithms}, 
      author={Amber L. Simpson and Michela Antonelli and Spyridon Bakas and Michel Bilello and Keyvan Farahani and Bram van Ginneken and Annette Kopp-Schneider and Bennett A. Landman and Geert Litjens and Bjoern Menze and Olaf Ronneberger and Ronald M. Summers and Patrick Bilic and Patrick F. Christ and Richard K. G. Do and Marc Gollub and Jennifer Golia-Pernicka and Stephan H. Heckers and William R. Jarnagin and Maureen K. McHugo and Sandy Napel and Eugene Vorontsov and Lena Maier-Hein and M. Jorge Cardoso},
      year={2019},
      eprint={1902.09063},
      archivePrefix={arXiv},
      primaryClass={cs.CV}
}
</pre>
<b>License</b><br>
Unknown
<br>
<br>
<h3>
2. Colon-Cancer-CT ImageMask Dataset
</h3>
<h3>2.1 Download ImageMask Dataset</h3>
 If you would like to train this Colon-Cancer-CT Segmentation model,
 please download our ImageMaskDataset from the Google Drive:  
 <a href="https://drive.google.com/file/d/1MVqe-0o-2n3U6KIVAIrE7G3Ea0Dyr161/view?usp=sharing">
Colon-Cancer-CT-ImageMask-Dataset.zip</a>.
Expand the downloaded and put it under the <b>./dataset</b> folder.
<br>
<pre>
./dataset
└─Colon-Cancer-CT
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>
<b>Colon-Cancer-CT Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/Colon-Cancer-CT_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images in the training and valid datasets is not large enough to use for the
 training set of our segmentation model.
<br>
<br>
<h3>2.2 Derivation of ImageMask Dataset</h3>
The folder structure of the original train dataset is as follows.
<pre>
./Task10_Colon
├─imagesTr
├─imagesTs
└─labelsTr
</pre>
We generated our own Colon-Cancer-CT dataset from all pairs of *.nii.gz files in <b>imagesTr</b> and <b>labelsTr</b> folders
by using a simple Python script <a href="./generator/ImageMaskDatasetGenerator.py">ImageMaskDatasetGenerator.py</a>.
<br><br>
<h3>2.3 Train Sample Images and Masks</h3>
<b>Train_sample_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_sample_masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3. Train TensorFlowFlexUNet Model
</h3>
 We trained the Colon-Cancer-CT TensorFlowFlexUNet model using the following
<a href="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Colon-Cancer-CT and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
This runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>
<b>Model parameters</b><br>
Defined a small <b>base_filters=16 </b> and large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large <b>num_layers=8</b> (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
; You may specify your own UNet class derived from our TensorFlowFlexModel
model         = "TensorFlowFlexUNet"
generator     =  False
image_width    = 512
image_height   = 512
image_channels = 3
num_classes    = 2
base_filters   = 16
base_kernels   = (11,11)
num_layers     = 8
dropout_rate   = 0.03
dilation       = (1,1)
</pre>
<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>
<b>Loss and metrics functions</b><br>
Specified "categorical_focal_dice_loss" and <a href="./src/dice_coef_multiclass.py">"dice_coef_hybrid"</a>.<br>
<pre>
[model]
loss           = "categorical_focal_dice_loss"
metrics        = ["dice_coef_hybrid"]
hybrid_alpha   = 1.6
hybrid_beta    = 0.4
</pre>
<b>Dataset class</b><br>
Specifed <a href="./src/ImageCategorizedMaskDataset.py">ImageCategorizedMaskDataset</a> class.
<pre>
[dataset]
class_name    = "ImageCategorizedMaskDataset"
</pre>
<br>
<b>Learning rate reducer callback</b><br>
Enabled the learning_rate_reducer callback and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.4
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with the patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b>RGB Color map</b><br>
Specified RGB color map dict for Colon-Cancer-CT 2 classes.<br>
<pre>
[mask]
mask_datatype= "categorized"
mask_file_format = ".png"
; Colon-Cancer-CT RGB color map dict for 1+1 classes.
; Background: black,  Colon-Cancer: dark_red
rgb_map = {(0,0,0):0,(210,20,20):1,}
</pre>
<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback</a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>
By using this callback, on every epoch change, the inference procedure can be called
 for 6 images in the <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> 
<br> 
<!--
As shown below, early in the model training, the predicted masks from our FlexUNet segmentation model showed 
discouraging results.
 However, as training progressed through the epochs, the predictions gradually improved. 
 <br> 
<br>
-->
<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 23,24,25)</b><br>
<img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/asset/epoch_change_infer_at_middle.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (epoch 47,48,49)</b><br>
<img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>
In this experiment, the training process was stopped at epoch 49 by EarlyStoppingCallback.<br>
<img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/asset/train_console_output_at_epoch49.png" width="1024" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/eval/train_metrics.png" width="520" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4. Evaluation
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/Colon-Cancer-CT</b> folder,
and run the following bat file to evaluate the TensorFlowUNet model for Colon-Cancer-CT.<br>
<pre>
>./2.evaluate.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer.config
</pre>
Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/asset/evaluate_console_output_at_epoch49.png" width="1024" height="auto">
<br><br>Image-Segmentation-Colon-Cancer-CT
<a href="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_focal_dice_loss) on this Colon-Cancer-CT/test was very low, 
and dice_coef_hybrid was high, as shown below.
<br>
<pre>
categorical_focal_dice_loss,0.0059
dice_coef_hybrid,0.9431
</pre>
<br>
<h3>
5. Inference
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/Colon-Cancer-CT</b> folder
and run the following bat file to infer segmentation regions for images using the trained TensorFlowUNet model for Colon-Cancer-CT.<br>
<pre>
>./3.infer.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/asset/mini_test_masks.png" width="1024" height="auto"><br>
<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for Colon-Cancer-CT Images of 512x512 pixels</b><br>
As shown below, the inferred masks look similar to the ground truth masks.<br>
<br>
<table>
<tr>
<th width="320" height="auto">Image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Inferred-mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/images/10016_18.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/masks/10016_18.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test_output/10016_18.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/images/10023_35.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/masks/10023_35.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test_output/10023_35.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/images/10038_11.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/masks/10038_11.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test_output/10038_11.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/images/10039_43.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/masks/10039_43.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test_output/10039_43.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/images/10077_69.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/masks/10077_69.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test_output/10077_69.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/images/10117_35.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test/masks/10117_35.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Colon-Cancer-CT/mini_test_output/10117_35.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1. The Medical Segmentation Decathlon</b><br>
Antonelli, M., Reinke, A., Bakas, S., Farahani, K., Kopp-Schneider, A., Landman, B. A., <br>
Litjens, G., Menze, B., Ronneberger, O., Summers, R. M., Van Ginneken, B., Bilello, M., <br>
Bilic, P., Christ, P. F., Do, R. K., Gollub, M. J., Heckers, S. H., Huisman, H., Jarnagin, W. R., <br>
...Cardoso, M. J. (2022). <br>
https://doi.org/10.1038/s41467-022-30695-9<br>
<a href="https://www.nature.com/articles/s41467-022-30695-9">
https://www.nature.com/articles/s41467-022-30695-9
</a>
<br><br>
<b>2. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br><br>
