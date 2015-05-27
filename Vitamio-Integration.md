**How to use the Vitamio API on your project with Eclipse :**

### I - Clone the Vitamio-Bundle from Github on your desktop :



### II - Import the VitamioBundle-master folder on your Eclipse’s workspace :
    
File -> Import… -> Android -> Existing Android Code Into Workspace
Select the Root Directory of your folder and click on Finish





### III - Make the dependency between your project and the InitActivity

Right click on your project -> Properties -> Android -> Library

Click on Add… and select the InitActivity folder

Then the library should be like shown below :


        
        Click on Apply -> Ok

### IV - To work on your project the API some modifications on the Manifest of your project are needed :

    Copy the selected lines in your AndroidManifest.xml file of your 
project between the tags <application> </application> :

    <activity
            android:name="io.vov.vitamio.activity.InitActivity"               `
            android:configChanges="orientation|screenSize|smallestScreenSize|keyboard|keyboardHidden|navigation"
            android:launchMode="singleTop"
            android:theme="@android:style/Theme.NoTitleBar"
            android:windowSoftInputMode="stateAlwaysHidden" />


### V - To be sure that the API has been correctly initialized you need to check it on your Activity 

Copy the selected lines in the onCreate method of your Activity, 
right after the super.onCreate call :

`if (!LibsChecker.checkVitamioLibs(this))`
            `return;`

### VI - Now you can start using the class from the InitActivity project, if you don’t know how to use them you can 
###    check the VitamioListActivity sample.








