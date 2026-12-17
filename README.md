# DSP_final_project
Applications of the GrabCut Algorithm in Background Removal and Image Blending
-------------------------------------------------------------------------------------------------
**How to use the code?**
1. Download and unzip all the files and folders
2. Open up and run "implementation.py".
3. After running "implemetation.py", you will get the segmented picture automatically stored in ./result
4. Open up and run "New_background_function.py" to put the picture on new background you choose.
-------------------------------------------------------------------------------------------------
**Meaning of each folder and files**  

Feathering_function.py &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp; ==>	Edge Smoothing with Gaussian Filter  
Feathering_function_version2.py ==>	Edge Smoothing with Gaussian Filter (better one)  
Grabcut_handmade.py  &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;           ==> handmade Grabcut function  
Implementation.py      &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;  &ensp;&ensp;&ensp;       ==> main function that performs grabcut, magic wand, and edge smoothing  
Magic_wand_function.py    &ensp;&ensp;&ensp;&ensp;   &ensp;&ensp;  ==> magic wand function that help improve the performance of grabcut result  
New_background_function.py  &ensp;&ensp;   ==> second main function that performs putting segmented picture on new background  

results&ensp;&ensp;&ensp;&ensp; &ensp;   &ensp; ==>  save all the results picture inside this folder  
raw_picture&ensp;&ensp; ==> some example input picture to be used  
Backgrounds &ensp;==> background picture library   

Edited by Chia-Sung Chang 12/20/2024

-------------------------------------------------------------------------------------------------
**Image sources / 圖片來源**

The sample images in `raw_picture/` and the background images in `Backgrounds/` were collected from the internet and are used only for non-commercial academic purposes. All rights belong to their original owners. If you own any of these images and would like it removed, please open an issue in this repository and it will be taken down promptly.

`raw_picture/` 與 `Backgrounds/` 中的圖片取自網路，僅供非商業的學術用途，版權皆屬原作者所有。如有侵權，請在本專案開 issue 告知，我會立即下架。
