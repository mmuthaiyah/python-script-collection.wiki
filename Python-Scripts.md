## ## moving all files from folders and subfolders to one folder

import os
import shutil

MAIN = r'D:\testfolder'

DIRS = r'D:\ASSETS-FOR-TESTING\images\New Folder'

for root, subdirs, files in os.walk(DIRS):
    print('root', root)
    print('subdirs', subdirs)
    print('files', files)
    for file in files:
        path = os.path.join(root, file)
        shutil.copy(path, MAIN)
