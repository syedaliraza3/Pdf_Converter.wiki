#  Download from GitHub
***
The complete examples package of Pdf_converter is hosted on Github. You can either download the ZIP file from here or clone the repository of Github using your favorite Github client.

In case you download the ZIP file, extract the folders on your local disk. The extracted files and folders will look like following image:

![Extracted files](https://raw.githubusercontent.com/syedaliraza3/Pdf_Converter_Final/master/Data/SampleFiles/Directory.PNG)

In extracted files and folders, you can find CSharp solution file. The project is created in Microsoft Visual Studio 2017. The Data folder contains two sub-folder(output_dir and input_dir).

The input_dir folder already contain some documents which can be converted by running the application. The converted files can be accessed from output_dir folder.

To run the examples, open the solution file in Visual Studio and build the project. If there are still any missing nuget packages then download them manually by executing following commands in Package Manager Console

> Install-Package Microsoft.CodeDom.Providers.DotNetCompilerPlatform -Version 2.0.1

> Install-Package Newtonsoft.Json

> Install-Package StyleCop.MSBuild

#  Adding Credentials
***
For converting the files to pdf format using Groupdocs Conversion CLoud SDK, a valid App SID and App Key should be entered in the code. For doing that open PdfConverter > default.aspx > default.aspx.cs from you solution explorer as shown below.

![default.aspx.cs](https://raw.githubusercontent.com/syedaliraza3/Pdf_Converter_Final/master/Data/SampleFiles/Default.PNG)

Now enter your credentials in the start of page load function by replacing the dumy values of common.MyAppSid and common.MyAppKey as shown below. If you dont have the credential then you can get them from [here](https://dashboard.groupdocs.cloud/#/apps).

![Credentials](https://raw.githubusercontent.com/syedaliraza3/Pdf_Converter_Final/master/Data/SampleFiles/Credentials.PNG)

# Run Application
***
For running the application right click on the PDFConverter project in solution explorer and click on 'Set as StartUp Project' as shown below and then run the project.

![Set as StartUp Project](https://raw.githubusercontent.com/syedaliraza3/Pdf_Converter_Final/master/Data/SampleFiles/StartUp.PNG)

Following page will be displayed when the link opens on browser, Panel A contain the list of files which are placed in input_dir and panel B will show the ones in output_dir. On clicking convert the files in input_dir will be converted into pdf format and will be saved in output_dir. To convert your own files you can add them in input_dir folder.

![Interface](https://raw.githubusercontent.com/syedaliraza3/Pdf_Converter_Final/master/Data/SampleFiles/Interface.PNG)
