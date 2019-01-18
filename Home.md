Welcome to the pytorch-CycleGAN-and-pix2pix wiki!


Output dir:/media/exfat/snapshots

cityscapes datasets:https://www.cityscapes-dataset.com/

bashrc append for conda2

export PATH="/home/zack/anaconda2/bin:$PATH"

. /home/zack/anaconda2/etc/profile.d/conda.sh

photo->lable eval:

https://github.com/mcordts/cityscapesScripts

OCNet eval code: https://github.com/PkuRainBow/OCNet

eval on pix2pix: https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix/issues/150

Tensorboard on pytorch: https://github.com/lanpa/tensorboardX

Eval 2Dis-self: model dir:/media/Hitachi/Self-inverse-Networks-PyTorch/checkpoints/cityscapes_pix2pix_Self_allLrelu400epoch2Dis_v4

branch name:/Self-inverse-allLrelu-2Dis, eval epoch<= 240


**RESIZED RESULTS**

dir=/home/yifan/resize_results/*_resize_color.jpg

label_dir = /home/Github/gtFine_all/*_gtFine_color.png

photo_dir = /home/Github/leftImg8bit_all/*_leftImg8bit.png

**L1loss**

results and outputs are in dir=/home/yifan/right_results/

+ AtoB/maps_pix2pix_Self/L1lossAndImg_195.csv

or

+ AtoB/facades_pix2pix_Self_no_dropout/L1lossAndImg_test.csv

