# Dataset File Structure
This page describes the dataset file structures that PP Label can import and export.

# General Import
If the dataset to be annotated doesn't contain any annotation, then there's not really any restrictions. Just put all the files under a single folder, PP Label wil walk through the folder and any subfolder to detect all files it can annotate based on file name extension.

# Classification
PP Label supports single class and multi class classification.

## Single Class Classification
Example Layout
```shell
PetImages/
├── Cat
│   ├── cat-1.jpg
│   ├── cat-2.png
│   ├── cat-3.webp
│   └── ...
├── Dog
│   ├── dog-1.jpg
│   ├── dog-2.jpg
│   ├── dog-3.jpg
│   └── ...
├── labels.txt
└── monkey.jpg

# labels.txt
monky
mouse
```
PP Label considers the folder name an image is in as it's category. So the three cat and three dog images will have label after import. monkey.jpg won't have label after import.

labels.txt is optional. You will input the path to this file during data import. You can list all labels in this file, one for each line. Label names can contain any character but this name will be used as the folder name during export. So avoid any character your os doesn't allow.


## Multi Class Classification
Example Layout
```shell
PetImages/
├── Cat
│   ├── cat-1.jpg
│   ├── cat-2.png
│   ├── cat-3.webp
│   └── ...
├── Dog
│   ├── dog-1.jpg
│   ├── dog-2.jpg
│   ├── dog-3.jpg
│   └── ...
├── cat-4.png
├── cat-5.png
├── dog-4.png
├── dog-5.png
├── monkey.jpg
└── labels.txt

# labels.txt
Cat/cat-1.jpg Cat Yellow
cat-4.png Cat Black
monkey.jpg Monkey Yellow Black
```

In multi class classification, images' annotation are only decided by labels.txt. The folder name isn't considered.

In labels.txt, each line's first part is the image's relative path `to the dataset base directory`, not to labels.txt. All other strings in the line will be a category for the image. You can specify other delimiters than space during import, so space in category name is also possible.

# Detection
PP Label supports two object detection dataset format: PASCAL VOC and COCO.

## PASCAL VOC
Example Layout:
```shell
├── Annotations
│   ├── 0001.xml
│   ├── 0002.xml
│   ├── 0003.xml
│   └── ...
├── JPEGImages
│   ├── 0001.jpg
│   ├── 0002.jpg
│   ├── 0003.jpg
│   └── ...
├── labels.txt
├── test_list.txt
├── train_list.txt
└── val_list.txt
```
Format for the xml fils is as follows
```text
<annotation>
	<folder>JPEGImages</folder>
	<filename></filename>
	<source>
		<database></database>
	</source>
	<size>
		<width></width>
		<height></height>
		<depth></depth>
	</size>
	<segmented>0</segmented>
	<object>
		<name></name>
		<pose></pose>
		<truncated></truncated>
		<difficult></difficult>
		<bndbox>
			<xmin></xmin>
			<ymin></ymin>
			<xmax></xmax>
			<ymax></ymax>
		</bndbox>
	</object>
</annotation>
```
