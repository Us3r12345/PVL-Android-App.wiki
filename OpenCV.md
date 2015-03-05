# OpenCV

## Einbindung von OpenCV

Für die Nutzung von OpenCV habe ich gerade den ersten wichtigen Hinweis in Introduction into Android Development unter <a href="http://docs.opencv.org/doc/tutorials/introduction/android_binary_package/android_dev_intro.html#android-mk-and-application-mk-scripts" title="Android.mk and Application.mk scripts">Android.mk and Application.mk scripts</a> gefunden. Darin steht im zweiten Satz: 
> Usually the file Application.mk is optional, <b>but in case of project using OpenCV</b>, when STL and exceptions are used in C++, it also should be created.