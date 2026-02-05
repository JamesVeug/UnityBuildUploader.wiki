Want to start uploading without the UI?

There's a few ways to do it depending on what you need

## Using command line / batch scripts
https://docs.unity3d.com/Manual/EditorCommandLineArguments.html

You can start an upload task via the command line using its GUID. 

The GUID can be found in the Upload Profiles `ProjectPath\BuildUploader\UploadProfiles`

```shell
"C:\Program Files\Unity\Hub\Editor\<Unity Version>\Editor\Unity.exe" -quit -nographics -batchmode -logFile logs.log -projectPath  "<Path To Your Unity Project>" -executeMethod Wireframe.BatchModeUtil.Execute 41cf5e
```

You can view logs in the `logs.log` that will accompany your .bat file.

> NOTE: You may encounter times when the command will instantly exit and no logs will appear in the `logs.log` file. When this happens, there is probably a hidden Unity.exe process running that requires you to use Task Manager to end the process.

There may also be times when the terminal never exits but the logs do update. Try adding `-async` for the task to be done asynchronously but complete.


## Using Menu Items
`Window->Build Uploader->Quick Upload->Generate Menu Items`

This will make a file in your `Assets/ThirdParty` folder with menu items to quickload upload an Upload Profile you've made.

eg: `Window->Build Uploader->Quick Upload->1. Default` Will trigger the upload with or without the Build Uploader window. 

NOTE: You won't get a confirmation popup when using any non-ui options. But when complete the Report can be seen in `Window->Build Uploader->Open Upload Tasks Window`


## Using your own static methods

You can make your own UploadTask, define what the sources, modifiers and destinations are and fire it mostly-async.

Example below to copy+paste into your project
```cs

public static void Execute()
{
    UploadProfile profile = UploadProfile.FromProfileName("Default");
    UploadTask task = new UploadTask(profile);
    task.Start();
}
```

Or if you want to build your own UploadConfigs without the UI

```cs
using System.Text;
using UnityEditor;
using UnityEngine;
using Wireframe;

/// <summary>
/// Example of
/// - Start a new build using an existing build config from the project settings
/// - Modifying the build that was created
/// - Uploading it to the internal branch on Steam
/// - Getting the report of the process with its logs
/// </summary>
public static class TestUploadTask
{
    [MenuItem("Test/TestBuildTask")]
    public static void Test()
    {
        UploadConfig uploadConfig = new UploadConfig("TestUploadTask");
        
        //
        // SOURCES
        //
        // These are what files will be uploaded
        // This example has 1 source
        // - This will try and find a build config from project settings with the given name
        BuildConfig buildConfig = BuildConfig.FromBuildName("Debugging Build");
        uploadConfig.AddSource(new UploadConfig.SourceData()
        {
            Source = new BuildConfigSource(buildConfig) // The source to use for this config.
        });
        
        
        //
        // MODIFIERS
        //
        // These modify the files from 'sources' after they have been copied to a temporary folder (aka: cache)
        // This example has 2 modifiers
        // - Ignore all files in folders named 'DoNotShip' (These are always included in builds using Mono)
        // - Ignore all files with 'ButDontShipItWithYourGame' in the filename (These are always included in builds using IL2CPP)
        var doNotShipFiles = new ExcludeFoldersModifier(".*DoNotShip", recursive:true, searchAllDirectories:false);
        uploadConfig.AddModifier(new UploadConfig.ModifierData(doNotShipFiles));
        
        var dontShipFiles = new ExcludeFilesModifier(".*ButDontShipItWithYourGame", recursive:true, searchAllDirectories:false);
        uploadConfig.AddModifier(new UploadConfig.ModifierData(dontShipFiles));
        
        
        //
        // DESTINATIONS
        //
        // These are where the files will be uploaded to
        // This example has 2 destinations
        // - Copy the build to the projects/Builds folder
        // - Upload the build to Steam on the internal branch
        uploadConfig.AddDestination(new UploadConfig.DestinationData()
        {
            Enabled = true, // When true this destination will be used in the upload.
            Destination = new LocalPathDestination(localPath:"{projectPath}/Builds") // Copy the files to the Builds folder in the project.
        });

        SteamUploadDestination steamDestination = new SteamUploadDestination();
        steamDestination.SetSteamApp(123456789); // Replace it with your actual Steam App ID
        steamDestination.AddSteamDepot(10000); // Replace it with your actual Steam Depot ID
        steamDestination.SetSteamBranch("internal"); // Upload to a branch named 'internal'
        uploadConfig.AddDestination(new UploadConfig.DestinationData()
        {
            Enabled = true, // When true, this destination will be used in the upload.
            Destination = steamDestination // Upload to Steam
        });
        
        
        //
        // Start the upload
        //
        
        // Set up the task
        UploadTask uploadTask = new UploadTask();
        uploadTask.AddConfig(uploadConfig);
        uploadTask.SetBuildDescription("#{buildVersion} v{version} - This was uploaded via C# and not the GUI.");
        uploadTask.OnComplete += (report)=>
        {
            StringBuilder log = new StringBuilder();
            if (report.Successful)
            {
                log.AppendLine("Build Task Completed Successfully");
            }
            else
            {
                log.AppendLine("Build Task Failed");
                foreach ((AUploadTask_Step.StepType Key, string FailReason) reason in report.GetFailReasons())
                {
                    log.AppendLine($"[{reason.Key}] {reason.FailReason}");
                }
            }
            
            log.AppendLine("Build Task Report:");
            log.AppendLine(report.GetReport());

            if (report.Successful)
            {
                Debug.Log(log.ToString());
            }
            else
            {
                Debug.LogError(log.ToString());
            }
        };
        
        // Start the task
        uploadTask.Start(invokeDebugLogs:false);
    }
}
```