Comparing the top tags identified by various models for various images. The tags shown are those assigned the highest probability by each model; the list stops once the probability falls too low.

The WD model is trained against Danbooru. The other models are all trained against ImageNet-21k, and were chosen as being reasonably sized to execute on a CPU-only machine with relatively limited memory.

[Danbooru](https://danbooru.donmai.us/) contains about 7M images and the model supports about 10,800 classes (tags).
[ImageNet-21k](https://www.image-net.org/) contains 14M images and 21,841 classes (tags).

![sUQbhVb](https://github.com/user-attachments/assets/214f940b-7ba0-4701-8433-d6664a81ac86)

| wd | vit_tiny | tf_efficientnet | vit_large_r50 | resnetv2_101x3 |
|---|---|---|---|---|
| english_text    | blackboard | blackboard | blackboard | thriftshop |
| no_humans   | bookshop | bookshop | sandwich_board | |
| book   | reading_room | library | bookshop | |
| bookshelf   | book | library | sign | |
| traditional_media   | library | desk_dictionary | menu | |
| sign | | | | |
| painting_(medium) | | | | |

![7H2Wlfx](https://github.com/user-attachments/assets/81eae4d4-b51a-4f78-816c-f04b29fc4b22)

| wd | vit_tiny | tf_efficientnet | vit_large_r50 | resnetv2_101x3 |
|---|---|---|---|---|
|english_text| park_bench | sandwich_board | document | tabloid/rag/sheet |
|photo_background| sandwich_board | motorized_wheelchair | conversational_partner | gendarme |
|1boy| segway | yellow_journalism/tabloid | bullhorn | check-in |
|cup| bus_stop | magazine | inquiry_agent | teleprompter |
|male_focus| signboard | print_media | maildrop | military_officer |
|chair | | | | |
|blue_shirt | | | | |
|holding | | | | |
|facial_hair | | | | |
|blue_sweater | | | | |
|mug | | | | |
|sitting | | | | |
|paper | | | | |
|solo | | | | |
|long_sleeves | | | | |
|shirt | | | | |
|table | | | | |
|holding_cup | | | | |
|microphone | | | | |
|black_hair | | | | |
|short_hair | | | | |
|outdoors | | | | |
|realistic | | | | |
|smile | | | | |
|coffee_mug | | | | |
|mature_male | | | | |
|newspaper | | | | |
|black_pants | | | | |
|sign | | | | |

![e5ZPHJW](https://github.com/user-attachments/assets/bf1faaeb-364e-45a7-99a0-fda05e261c73)

| wd | vit_tiny | tf_efficientnet | vit_large_r50 | resnetv2_101x3 |
|---|---|---|---|---|
| no_humans | cockhorse | iron | china | cockhorse |
| cat | iron | ink_bottle | plate | bumper_car |
| animal_focus | pen-and-ink | lighter | wedgwood | artwork |
| white_background | bookend | linocut | butter_dish | bookend |
| simple_background | butter_dish | zamboni | bell_jar | ashtray |
| clothed_animal | | | | |
| english_text | | | | |
| animal | | | | |
| cigarette | | | | |
| solo | | | | |
| vest | | | | |
| jacket | | | | |
| leather_jacket | | | | |

**Models**

* wd - [link](https://huggingface.co/SmilingWolf/wd-eva02-large-tagger-v3) 
* vit_tiny - [link](huggingface.co/timm/vit_tiny_r_s16_p8_224.augreg_in21k) - [paper](https://arxiv.org/pdf/2106.10270)
* tf_efficientnet - [link](huggingface.co/timm/tf_efficientnetv2_b3.in21k) - [paper](https://arxiv.org/abs/2104.00298)
* vit_large_r50 - [link](huggingface.co/timm/vit_large_r50_s32_224.augreg_in21k)  - [paper](https://arxiv.org/pdf/2106.10270)
* resnetv2_101x3 - [link](https://huggingface.co/timm/resnetv2_101x3_bit.goog_in21k) - [paper](https://arxiv.org/pdf/1912.11370)
