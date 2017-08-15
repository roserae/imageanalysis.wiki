

# Renaming images

    `import os

    PrevName = raw_input('current filename = ')
    NewName = raw_input('new filename = ')

    os.rename(PrevName, NewName)`


# Cropping Images

    `import numpy as np
    import matplotlib.pyplot as plt
    import Image
    import matplotlib.widgets as widgets

    def onselect(eclick, erelease):
        if eclick.ydata>erelease.ydata:
            eclick.ydata,erelease.ydata=erelease.ydata,eclick.ydata
        if eclick.xdata>erelease.xdata:
            eclick.xdata,erelease.xdata=erelease.xdata,eclick.xdata
        ax.set_ylim(erelease.ydata,eclick.ydata)
        ax.set_xlim(eclick.xdata,erelease.xdata)
        fig.canvas.draw()

    fig = plt.figure()
    ax = fig.add_subplot(111)
    filename=raw_input('filename = ')
    im = Image.open(filename)
    arr = np.asarray(im)
    plt_image=plt.imshow(arr)
    rs=widgets.RectangleSelector(
        ax, onselect, drawtype='box',
        rectprops = dict(facecolor='cyan', edgecolor = 'cyan', alpha=0.75, fill=True))
    plt.show()`

# Separating video into frames

    `import cv2

    print(cv2.__version__)

    filename = raw_input('filename = ')

    vidcap = cv2.VideoCapture(filename)

    success,image = vidcap.read()

    count = 0

    success = True

    while success:

      success,image = vidcap.read()

      print 'Read a new frame: ', success

      cv2.imwrite("filename%d.tif" % count, image)     # save frame as tif file

      count += 1` 
