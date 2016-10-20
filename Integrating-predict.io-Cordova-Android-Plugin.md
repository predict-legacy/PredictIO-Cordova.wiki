### To install the plugin, follow these steps:

- Make sure your computer environment is set for latest Cordova.
- Add predict.io plugin to your project (command-line: `cordova plugin add https://github.com/predict-io/PredictIO-Cordova.git` command in your-project-name\ folder)
- Replace _YOUR_API_KEY_ with your API_KEY provided by predict.io in "_YOUR_PROJECT_\plugins\mobi.predictio.sdk.plugin\plugin.xml" file.
- To begin tracking, you would need to call start method
- Build (command-line: `cordova build`)
- Run (command-line: `cordova run android`)

> **Note:** If the app killed by OS or closed by pressing the back button, javascript methods would not fire until the app reopened. For more details [Cordova Android Lifecycle](https://cordova.apache.org/docs/en/latest/guide/platforms/android/#what-makes-android-different)
