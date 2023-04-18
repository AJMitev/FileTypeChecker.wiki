# FileTypeChecker Library Documentation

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
