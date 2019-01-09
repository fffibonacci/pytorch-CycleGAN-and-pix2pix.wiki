#test_pix2pix.sh

--dataroot ~/Github/ \  #default: find file named "test", link /home/yifan/Github/test  to yours

--loadSize 256 \
--name $NAME \  # export NAME=model_name
--model pix2pix \
--which_model_netG unet_256 \
--which_direction BtoA \
--dataset_mode aligned \
--norm batch \
--phase test \
--how_many 500 \   #test file contains 500 pictures
--results_dir ~/results/no_cropAtoB \ 