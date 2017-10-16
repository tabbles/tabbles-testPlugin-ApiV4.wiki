Welcome to the tabbles-testPlugin-ApiV4 wiki!

## Build and deployment
* Open and build the solution with Visual Studio
* Take output "testplugin.dll" and copy in %appdata%\Tabbles\Plugins (or %appdata%\Confidential\Plugins )


## Api functions we implemented so far
So far (16-Oct-17) we implemented 3x API functions (in plugin.cs), to be called with _await_: 
* Api.createTagWithDefaultColor(tagName);
* Api.tagFiles(tags: tags, files: filesToTag);
* Api.untagFiles(tags: tags, files: filesToTag);

## Events implemented
So far (16-Oct-17) 4x events (in pluginWindow.xaml.cs) that you can listen by implemnting the interface TaggerApi.IEventListener : 
* onFilesTagged(IEnumerable<file> files, IEnumerable<tag> tags);
* onFilesUntagged(IEnumerable<file> files, IEnumerable<tag> tags);
* onTagCreated(tag tag); 
* onTagsDeleted(IEnumerable<tag> tags);

If you have requests or comments, please send them to info@tabbles.net 

Thanks 👍 
Andrea & Maurizio