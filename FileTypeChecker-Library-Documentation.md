FileTypeChecker is a C# library that allows you to determine the file type of a given file based on its binary signature. 

## Installation
You can install FileTypeChecker using the NuGet package manager or by downloading the source code from the GitHub repository.

### Using NuGet
1. Open the NuGet package manager in Visual Studio
2. Search for "FileTypeChecker"
3. Click on "Install"

### Downloading from GitHub
1. Clone the repository to your local machine
2. Build the solution in Visual Studio
3. Reference the FileTypeChecker.dll in your project

## Usage

The FileTypeChecker library provides a static `FileTypeChecker.CheckFileType` method that takes a file path as input and returns the file type as a `string`. 

```csharp
using FileTypeChecker;

// ...

string fileType = FileTypeChecker.CheckFileType(filePath);
Console.WriteLine("The file type is: " + fileType);
```

You can also check the file type by passing a Stream object:

```csharp
using FileTypeChecker;

// ...

using (FileStream stream = new FileStream(filePath, FileMode.Open))
{
    string fileType = FileTypeChecker.CheckFileType(stream);
    Console.WriteLine("The file type is: " + fileType);
}
```
## Supported File Types
FileTypeChecker can determine the file type for the following file types:

BMP
GIF
PNG
JPEG
TIFF
PDF
ZIP
RAR
7Z
MP3
WAV
AVI
MP4
MOV
MKV

## Contributing
If you find a bug or want to suggest a new feature, please open an issue on the GitHub repository. Pull requests are also welcome.

## License
FileTypeChecker is licensed under the MIT License. See the LICENSE file in the GitHub repository for more information.
