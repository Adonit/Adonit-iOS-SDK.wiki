# Public Releases
## Create a Release Archive
1. In Xcode, open your copy of the JotConnectAndSDK repo
2. Select the JotTouchSDKTestRunner scheme
3. Clean the project (_Product->Clean_)
4. Run the unit tests and make sure they pass (_Product->Test_)
5. Select the JotTouchSDKFramework scheme
6. Archive the project (_Product->Archive_)

## Update Documentation
1. Make any documentation changes that are necessary 
   * CHANGE_Log.md
   * UPGRADE.md
   * README.md
2. Generate a new documentation set  
   _appledoc PathToArchivedFramework --project-name JotTouchSDK --project-company Adonit -d -o ~/Desktop_

## Commit and Push your Changes to JotConnectAndSDK
1. Perform a commit with the message "Archive for release vx.x.x.x"  
   _git commit -m "Archive for release vx.x.x.x"_
2. Add a tag using a similar message  
   _git tag "vx.x.x.x"_
3. Push your changes  
   _git push_
4. Push your new tag  
   _git push --tags_

## Commit and Push your Changes to JotTouchSDK
1. Copy the archive you created from DerivedData/Build/Intermediates/.../Uninstalled Products to JotTouchSDK
2. Copy any documentation files that have changed from JotConnectAndSDK
3. Commit your changes  
   _git commit -m "Version x.x.x.x"_
4. Add a tag using a similar message  
   _git tag "vx.x.x.x"_
5. Push your changes  
   _git push_
6. Push your new tag  
   _git push --tags_

## Commit and Push your Changes to JotTouchSDK Wiki
1. Create a local copy of the JotTouchSDK Wiki  
   _git clone https://github.com/Adonit/JotTouchSDK.wiki.git_
2. Copy the docset you created earlier
3. Commit your changes  
   _git commit -m "Version x.x.x.x"_
4. Push your changes  
   _git push_

# Beta Releases
1. Create an archive on your development machine
2. Compress the resulting framework
3. Rename the zipped framework to 'JotTouchSDK-vx.x.x.x'.zip
4. Copy the zipped framework to Software/SDK/Private Releases on Dropbox
5. Email the Dropbox link to whoever you want to give access to the beta