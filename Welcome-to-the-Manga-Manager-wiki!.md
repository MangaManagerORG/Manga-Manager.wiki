Currently there's the following tools inside Manga-Manager:
## Cover Manager

Lets you Add/Remove covers from your .cbz files

## Volume Manager

Lets you rename your .cbz file to include volume number or add it to ComicInfo.xml inside .cbz

### How to use it:
#### Set covers
1. Run script
2. Select all covers you want to apply<br>

3. Select if you want to overwrite or not.<br>

##### Overwrite: YES

~~~~
This will search for the first image and will back it up as OldCover_001.ext.bk and delete it
Then, the script will create a file named 000000.ext with the new cover
~~~~

##### Overwrite: NO
~~~~
This will create a file named 000000.ext.
If there is already an image named that, it will be renamed to OldCover_0000.ext.bk 
~~~~

##### To delete cover:
I click "Delete covers" and select the files which I want to remove the images from.
They will be added to the queue and will be marked with a recycle bin image that says DELETE.


##### How I personally use this tool:

~~~~
The first thing I do is locate the cover images I am going to use. And name them after the volume they are from

Then i press 'Delete cover' and proceed to select all images whom i want their cover removed.

After that I click the button to select

#### Delete covers

1. After opening the tool click `Delete Covers`
2. Select the .cbz that you want to remove the cover.
3. Click process
4. Wait

#### Recover covers

## Manga Tagger

Its a metadata editor. Fast and bulk edit is one of it's features
