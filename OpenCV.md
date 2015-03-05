## Benutzung
<p>
  <ul>
    <li>Der OpenCV Manager muss installiert werden!</li>
  </ul>
</p>
## Nutzliche Links
### Links von OpenCV
<a href="http://docs.opencv.org/doc/tutorials/introduction/android_binary_package/android_dev_intro.html#android-dev-intro" title="Introduction into Android Development">Introduction into Android Development</a><br>
<a href="http://docs.opencv.org/doc/tutorials/introduction/android_binary_package/O4A_SDK.html#o4a-sdk" title="OpenCV4Android SDK">OpenCV4Android SDK</a><br>
<a href="http://docs.opencv.org/doc/tutorials/introduction/android_binary_package/dev_with_OCV_on_Android.html#dev-with-ocv-on-android" title="Android Development with OpenCV">Android Development with OpenCV</a><br>
<a href="http://opencv.org/platforms/android.html" title="Android/OpenCV">Android/OpenCV</a>
## Einbindung von OpenCV

Für die Nutzung von OpenCV habe ich gerade den ersten wichtigen Hinweis in Introduction into Android Development unter <a href="http://docs.opencv.org/doc/tutorials/introduction/android_binary_package/android_dev_intro.html#android-mk-and-application-mk-scripts" title="Android.mk and Application.mk scripts">Android.mk and Application.mk scripts</a> gefunden. Darin steht im zweiten Satz: 
> Usually the file Application.mk is optional, <b>but in case of project using OpenCV</b>, when STL and exceptions are used in C++, it also should be created.

<p>An dieser Stelle <a href="http://docs.opencv.org/doc/tutorials/introduction/android_binary_package/O4A_SDK.html#general-info" title="General info">General info</a> an der Stelle <b>apk</b> findet man welche Pakete installiert werden müssen um OpenCV auf einem Android Smartphone zu verwenden.</p>