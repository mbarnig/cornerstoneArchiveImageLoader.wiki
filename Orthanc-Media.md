The Orthanc REST API call   

http://localhost:8042/patients/{id}/media

creates a ZIP archive for media storage with DICOMDIR.

The generated DICOMDIR file does not contain the "Series Description" because this is a Type-3 tag, resulting in a so-called "Extended SOP Class" that implies a specific treatment in the DICOM Conformance Statement:

http://dicom.nema.org/medical/Dicom/2016a/output/chtml/part02/sect_7.3.html

An optional argument "?extended" was recently added to the media call which adds a Type-3 tag "Series Description" to the DICOMDIR file, while generating a warning in the Orthanc logs.

http://localhost:8042/patients/{id}/media?extended

![orthanc log](https://github.com/mbarnig/cornerstoneArchiveImageLoader/blob/master/images/dicomdir_type3.png)   

The [dumpDICOMDIR](https://github.com/mbarnig/cornerstoneArchiveImageLoader/blob/master/src/imageLoader/archive/dumpDICOMDIR.js) function of the present project does not use the Type-3 tag, but reads the series description from the first instance of the series in the archive, to comply with standard DICOMDIR files.