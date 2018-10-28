# User Interface
***
The user interface of this application is made on Asp.net web forms. For any change in the interface you can edit the default.aspx file as shown below.

![Edit Interface](https://raw.githubusercontent.com/syedaliraza3/Pdf_Converter_Final/master/Data/SampleFiles/Edit_Interface.PNG)

# Conversion Request
***
The paths of the folders accessed by the application can be changes from default.aspx.cs. This class is accessing all the files in input_dir folder and sending conversion requests to server one by one.

        string[] sourceFileArray = Directory.GetFiles(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, @"../Data/input_dir"));
        foreach (var filePath in sourceFileArray)
        {
            //Executing the conversion function for each file path in the array.
            var fileName = Path.GetFileName(filePath);
            //Common.inputGUIDFile = q;
            Conversion.ConvertToPdfStream(fileName);
        }

To send the request to Conversion Cloud there is a separate static class named 'Conversion.cs'. A static method 'ConvertToPdfStream' is called for each file in the input_dir folder which sends stream as response. This stream response is then converted into file by using following code.

            Stream response = apiInstance.ConvertToPdfStream(request);

            using (System.IO.FileStream output = new System.IO.FileStream(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, @"../Data/output_dir/") + Path.GetFileNameWithoutExtension(fileName) + ".pdf", FileMode.Create))
            {
                response.CopyTo(output);
            }

# Display Results
***
After the files are converted 'getDestinationList()' method is called. It displays the converted files on Panel B by using the following code.

    protected void getDestinationList()
    {
        //Getting all the file paths from input directory.
        string[] destinationFileArray = Directory.GetFiles(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, @"../Data/output_dir"));
        List<ListItem> destinationFiles = new List<ListItem>();
        foreach (string filePath in destinationFileArray)
        {
            destinationFiles.Add(new ListItem(Path.GetFileName(filePath), filePath));
        }

        //populating the Panel B list with destination file names.
        destinationList.DataSource = destinationFiles;
        destinationList.DataBind();
    }
 