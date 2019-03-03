#How to create a new plugin
To create a plugin, you have to create an app, with an activity that will have an intent filter that looks like this:

            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="com.eltonkola.kidstv.plugin.PLUGIN_APPLICATION"/>
            </intent-filter>

, on your activity you can have the logic you need to, locate the videos and make the user browse your content, the final step is the download process. We advice you to use our integrated download manager, just in case we decide to make changes to the app, and you wont need to update your plugin. To do so, just send a broadcast intent like the following:

    val DOWNLOAD_URL = "com.eltonkola.kidztv.DOWNLOAD_URL"
    val TITLE = "com.eltonkola.kidztv.TITLE"
    val FILE_NAME = "com.eltonkola.kidztv.FILE_NAME"

    val ACTION = "com.eltonkola.kidztv.action.START_DOWNLOAD_SERVICE"

    private fun downloadFromUrl(youtubeDlUrl: String, downloadTitle: String, fileName: String) {
        val intent = Intent(ACTION)
        intent.putExtra(DOWNLOAD_URL, youtubeDlUrl)
        intent.putExtra(TITLE, downloadTitle)
        intent.putExtra(FILE_NAME, fileName)
        sendBroadcast(intent)
    }

#Distribute the plugin
If you want the community to use your plugin, feel free to modify the wiki page, adding a link of your plugin. 
We may ask you to host the apk on our repo or/and do some auditing, for security reasons.

#Sample plugin:

You can find a sample youtube plugin here:

[https://github.com/eltonkola/kidztv/tree/master/yourtubedownloader](https://github.com/eltonkola/kidztv/tree/master/yourtubedownloader)
