The steps below describe the procedure for having `Custom Themes in Dashboard`.

**During Deployment:**

1. Go to dashboard's `src/webapp/resources` folder. Edit `themeMapping.json` as follows:

   ```js
   // Sample data
   {
    "baseDir": "webapp/resources/customTheme",
    "themes": [{
      "displayname": "theme1",
      "filename": "theme1.css",
      "subdir": "dir1"
    },
    {
      "displayname": "theme2",
      "filename": "theme2.css",
      "subdir": "dir2"
    }]
   }
   ```

   The above `JSON` requires two new directories to be created, namely dir1 and dir2(It can be given user friendly 
   names). Place the theme files in their respective directories.

1. Append following two keys in the dashboard's `manifest.yml`:
   ```
   PRE_PROVIDED_DEFAULT_THEME_NAME: theme1
   ENABLE_UPLOAD_THEME_FEATURE: true
   ```
   `PRE_PROVIDED_DEFAULT_THEME_NAME` key sets the theme1 as default Theme for the `Dashboard` application. And 
   `ENABLE_UPLOAD_THEME_FEATURE` keys enables the user to upload files through `Dashboard's User Interface` at run 
    time. It can be set to false to switch off the upload feature. 

**Through User Interface[At Run Time]:**

1. If `ENABLE_UPLOAD_THEME_FEATURE` is set to true `manifest.yml`, then Themes can be uploaded/applied through 
   Dashboard's User Interface. The uploaded/applied Themes will be saved in LoggedIn Users's profile.




