# File Explorer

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
