1. Download project SDK source code
---

```shell
git clone https://github.com/FacePlusPlus/MegviiLicmgr-Android-SDK.git
```

Note: if you are not using the latest version, please find corresponding version in [tags](https://github.com/FacePlusPlus/MegviiLicmgr-Android-SDK/tags).

2. Download Face++ Face SDK
---

Please create an account on [Face++ website](https://www.faceplusplus.com/), and download Android SDK (Online Licensing version) from the console. (For Offline Licensing version, please contact our sales: business@faceplusplus.com)

![Face++ Face SDK](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_001.png)

3. Import .so Library
---

* Open Android Studio, choose `Open an existing Android Studio project`, navigate into the directory that contains SDK source code. (You may wait for seconds, because AS is sometimes slow), choose `MGLicenseManagerSDK`folder, click OK;

![Face++ import](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_014.png)

* After this project is imported into Android Studio (Note: if your ndk-build is not installed by AS, you'll have to set the directory of ndk-build. Choose `local.properties` and add `ndk.dir=[your ndk-build dir]`), you will see gradle did not run successfully, which is because .so library needs to be imported;

* Unzip the SDK downloaded from Face++ website, copy .so library to `MGLicenseManagerSDK/src/main/jni` folder as follows:

![Face++ import so](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_015.png)

* Click 'gradle > refresh all Gradle projects', now you have imported .so library successfully.

![Face++ gradle refresh](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_016.png)

4. Export SDK
---

* SDK can be exported as aar file for Android Studio, or jar + *.so file for Eclipse;
* Uncollapse gradle functions on right side, double click `MGLicenseManagerSDK > :MGLicenseManagerSDK > Task > other > releaseAll`, gradle will start compiling automatically;

![releaseAll](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_018.png)

* We will then see `release` folder in Project view on left side, which contains exported SDK and algorithm models (due to dependency, sometimes you may have to click `releaseAll` twice to export all the SDK);

![finish export](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_017.png)

5. Next Step
---

* After compiling a static library, you need to [integrate this SDK into your project](https://github.com/FacePlusPlus/MegviiLicMgr-Android-SDK/wiki/%E9%9B%86%E6%88%90%E5%88%B0%E4%BD%A0%E7%9A%84%E9%A1%B9%E7%9B%AE%E4%B8%AD); 
* You can learn more about how to use [LicMgr Android SDK API](https://github.com/FacePlusPlus/MegviiLicMgr-Android-SDK/wiki/%E6%8E%88%E6%9D%83%E7%AE%A1%E7%90%86-Android-API).