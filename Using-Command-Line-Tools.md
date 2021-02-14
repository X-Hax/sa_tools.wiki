In addition to GUI tools like Texture Editor and SAMDL, SA Tools include several command line tools useful for scripting and other purposes. These tools are located in `SA Tools\bin`. The `bin` folder contains a readme file with a brief overview of all command line tools.

## Adding the PATH environment variable

To make using command line tools easier, add the `bin` folder to your system `PATH` environment variable. Go to System Properties, Advanced and Click "Environment Variables...". You will see the following window:


![Environment Variables](https://user-images.githubusercontent.com/23312549/107878433-fd52f200-6f15-11eb-9f5b-e90d351286ab.png)


Select `Path` in in User Variables and click "Edit...". The click New and type the location of your SA Tools' `bin` folder. Example:


![Add New Environment Variable](https://user-images.githubusercontent.com/23312549/107878513-8b2edd00-6f16-11eb-89bf-7fe910793324.png)


You can now run the tools from any folder in the command prompt.


## Examples and usage
One way to launch the command prompt in the folder you need is opening the folder in Explorer and typing `cmd` in the address bar:


![Typing CMD](https://user-images.githubusercontent.com/23312549/107878688-b960ec80-6f17-11eb-984f-3391717597bc.png)
Hit Enter and you can now use the command line tools in this folder:


![Command Prompt](https://user-images.githubusercontent.com/23312549/107878729-eca37b80-6f17-11eb-9ff4-4f1356a096af.png)

To learn how to use a specific tool, run it without command line arguments.
![ObjScan example](https://user-images.githubusercontent.com/23312549/107878787-368c6180-6f18-11eb-87df-40be3f53b01c.png)


Example: Scanning SA1 STG01.PRS for levels and models using the Object Scanner. Type the following in the command prompt and press Enter:


 `objscan SA1 STG01.PRS C900000 all`

Note: the file STG01.PRS must exist in the folder you're running the command in (`D:\test` in this example).

![ObjScan example 2](https://user-images.githubusercontent.com/23312549/107878816-69cef080-6f18-11eb-8832-b8d721c2f966.png)
