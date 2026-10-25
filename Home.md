# File Explorer

## File & Folder Tagging

You can add custom tags to any type of file or folder. Tagging does not change the names or contents of your files, and their modification dates remain unchanged. If files are renamed or moved to another folder, the tag information is preserved—even when File Explorer is not running.

### How does it work?

File Explorer creates shortcut (.lnk) files for each tagged file or folder, and all tagging information is stored in these shortcuts. This ensures that the files can still be located via the shortcuts even if they are renamed or moved to another folder. These shortcuts are stored in the **\Shortcuts\Tags** folder. To prevent the loss of tagging information, the contents of this folder should not be modified; therefore, these folders are hidden. If you move FileExplorer.exe to another folder, you must ensure that this folder is moved along with it.

If the path to a tagged file that you moved to another folder cannot be found for any reason, a dialog box will appear to let you specify the new path and restore the file.

![Tag Error](https://github.com/omeryanar/Resources/blob/master/FileExplorer/TagError1.png)

![Tag Error](https://github.com/omeryanar/Resources/blob/master/FileExplorer/TagError2.png)

## How to build from source

Main requirement is to have a WPF Component Subscription from DevExpress: https://www.devexpress.com/products/net/controls/wpf/ 

The rest is straightforward: restore Nuget packages and build the project.

## How to develop a preview pane plugin

Inherit from UserControl and IPreviewExtension

```csharp
public partial class TextViewer : UserControl, IPreviewExtension
```

Add [Export] and [ExportMetadata] attributes

```csharp
ExportMetadata(nameof(IPreviewExtensionMetadata.DisplayName), "Text Viewer")]
[ExportMetadata(nameof(IPreviewExtensionMetadata.SupportedFileTypes), "txt|cs|cpp")]
[ExportMetadata(nameof(IPreviewExtensionMetadata.Version), "1.0")]
public partial class TextViewer : UserControl, IPreviewExtension
```

Move your compiled assembly (.DLL file) into "PreviewExtensions" folder. Your extension will be activated if a file is selected from the supported file types.
