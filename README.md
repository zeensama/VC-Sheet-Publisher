# VC Sheet Publisher

A pyRevit command for exporting selected Autodesk Revit sheets to PDF and DWG.

## Download and install

1. Download [VC-Sheet-Publisher.zip](./VC-Sheet-Publisher.zip) and extract it.
2. Copy the extracted `VC Sheet Publisher.extension` folder into `%APPDATA%\pyRevit\Extensions` or a custom extension directory configured in pyRevit.
3. In Revit, choose **pyRevit → Reload**, then open **VC tools → Publish → VC Sheet Publisher**.

Install pyRevit on the Revit version you use before adding the extension. If your existing VC Tools installation already contains Sheet Publisher, keep one active copy of the command.

## Export

Select and order your sheets, choose combined PDF, separate PDFs, or both, then choose whether to export DWG and create separate output folders. Preview the planned paths before exporting.

The archive includes the PDF merge engine and its third-party notices under `pdf-engine`.
