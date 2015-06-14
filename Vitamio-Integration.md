### **How to use the Vitamio API on your project within Eclipse :**

## 1 - Clone the [Vitamio Bundle Repository](https://github.com/yixia/VitamioBundle) from Github on your desktop.

## 2 - Import the VitamioBundle-master folder on your Eclipse’s workspace :
    
File -> Import… -> Android -> Existing Android Code Into Workspace : 

_Select the Root Directory of your folder and click on Finish_


### 3 - Make the dependency between your project and the InitActivity

Right click on your project -> Properties -> Android -> Library :

_Click on Add… and select the InitActivity folder_

_Click on Apply -> Ok_

### 4 - Changes to apply to your AndroidManifest.xml :

 _Copy the selected lines in your AndroidManifest.xml file of your project between the **application** tags :_

    
      <activity
             android:name="io.vov.vitamio.activity.InitActivity"               
             android:configChanges="orientation|screenSize|smallestScreenSize|keyboard|keyboardHidden|navigation"
             android:launchMode="singleTop"
             android:theme="@android:style/Theme.NoTitleBar"
             android:windowSoftInputMode="stateAlwaysHidden" />
  





## 5 - To be sure that the API has been correctly initialized you need to check it on your Activity 

Copy the selected lines in the onCreate method of your Activity, 
right after the super.onCreate call :

`if (!LibsChecker.checkVitamioLibs(this))`
            `return;`

## 6 - Now you can start using the class from the InitActivity project, if you don’t know how to use them you can check [the Vitamio Documentation for the Official Website](https://www.vitamio.org/en/docs/Basic/).








