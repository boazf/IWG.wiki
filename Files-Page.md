The files page is not accessible from the menu. In order to access this page, you should enter in the browser address line http://your-device-IP-address/files. This page can be used in order to view and/or modify the content of the micro SD card.<br/>

The files web page looks as follows:<br/>
<kbd>
<img alt="Files Screenshot" src="https://github.com/boazf/IWG/blob/master/images/FilesScreenshot.png" /><br/>
</kbd><br/>
The address line looks as follows:<br/>
![Files Address Line](https://github.com/boazf/IWG/blob/master/images/FilesAddressLine.png)<br/>
The address line contains the path to the current directory that the page lists its content. The '~' sign stand for the root directory.<br/>
By clicking on the following symbols, it is possible to do the following actions:
<table>
  <tr>
    <td>
      <h4>Symbol</h4>
    </td>
    <td>
      <h4>Location</h4>
    </td>
    <td>
      <h4>Action</h4>
    </td>
  </tr>
  <tr>
    <td>
      <img alt="Add Directory Symbol" src=https://github.com/boazf/IWG/blob/master/images/AddDirSymb.png/>
    </td>
    <td>
      Right of the address line
    </td>
    <td>
      Create a new directory in the current directory.
    </td>
  </tr>
  <tr>
    <td>
      <img src=https://github.com/boazf/IWG/blob/master/images/UploadFileSymb.png alt="Upload File Symbol"/>
    </td>
    <td>
      Right of the address line
    </td>
    <td>
      Upload a file to the current directory
    </td>
  </tr>
  <tr>
    <td>
      <img src=https://github.com/boazf/IWG/blob/master/images/DeleteSymb.png alt="Delete Symbol"/>
    </td>
    <td>
      Left side of a file or directory line
    </td>
    <td>
      Delete a file or a directory, depending of the specific item listed in the line.
    </td>
  </tr>
  <tr>
    <td>
      <img src=https://github.com/boazf/IWG/blob/master/images/ChangeDirSymb.png alt="Change directory Symbol"/>
    </td>
    <td>
      Left side of a directory line
    </td>
    <td>
      Change the current directory.
    </td>
  </tr>
  <tr>
    <td>
      <img src=https://github.com/boazf/IWG/blob/master/images/DownloadFileSymb.png alt="Download File Symbol"/>
    </td>
    <td>
      Left side of a file line
    </td>
    <td>
      Download the file to the local file system.
    </td>
  </tr>
</table>

In order to navigate back to a parent directory, you can click the name of the directory to which you want to navigate to in the address line.<br/>

The logs directory contains log files from various dates. The log file name represents the date and time when the file was created. The maximum size of each log file is just slightly more than 4MB. The content of the log file is controlled by the various macros defined in the common.h header file. The content of the log files may help in finding problems in the code.<br/>

For example, in order to edit the config.txt file, it is possible to download it from the root directory, edit it and save it. Then upload it to the root directory.<br/>

When uploading and downloading files, the file names are preserved. However, if you download a file and there is already a file with the same name in the download directory, the downloaded file will be renamed. This is done by the browser.<br/>

The wwwroot directory contains all the files required to render the web pages supported by the device.
