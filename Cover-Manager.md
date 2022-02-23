# Set covers
1. Run script
2. Select all covers you want to apply<br>
3. Select if you want to overwrite or not.<br>

## Overwrite: YES

~~~~
This will search for the first image and will back it up as OldCover_001.ext.bk and delete it
Then, the script will create a file named 000000.ext with the new cover
~~~~

## Overwrite: NO
~~~~
This will create a file named 000000.ext.
If there is already an image named that, it will be renamed to OldCover_0000.ext.bk 
~~~~


# Delete covers

1. After opening the tool click `Delete Covers`
2. Select the .cbz that you want to remove the cover. 
They will be added to the queue and will be marked with a recycle bin image that says DELETE.
3. Click process
4. Wait


# Recover covers

The changes are always backed up. 

This means that if a cover was deleted or overwritten, it will actually be renamed to "OldCover_<filename.ext>.bak"

What the tool does is rename back the file and delete any image named the same or 000.ext if it was appended.

Note: each file change only backs up once. If you delete 2 covers from the same file the first one will be deleted.

1. After opening the tool click `Recover Covers`
2. Select the .cbz that you want to Recover the cover. 
They will be added to the queue and will be marked with a green rounded arrow image that says RECOVER.
3. Click process
4. Wait

# How I personally use this tool:

1. I delete all covers that i don't want
2. Refresh covers and delete again if needed
3. Load covers from the downloaded cover images
4. Setting: Enable auto open CBZ
5. Select first CBZ/chapter from a volume and apply the cover
6. Repeat #5 for each volume
7. Process
8. Refresh covers.
9. Change to Volume Manager if not done earlier