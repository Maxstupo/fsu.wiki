## Properties
Properties are named values that can have additional metadata associated with them (e.g. the unit of measurement the property is in). They are heavily used with [[format templates|format templates]], there are currently two types of properties.

---

### Item Properties
Item properties are properties of individual items in the stream. They are unique to each item, and generally require some sort of processing to retrieve them from the item. Some examples of item properties include file size, file hash, video duration, width/height of images or videos.

#### Property Providers
Item properties are provided using providers. Currently, there are two property providers in fsu. The basic property provider provides simple information about files, and the extended file property provider provides windows specific property details about the file using [Win32 props](https://docs.microsoft.com/en-us/windows/win32/properties/props).

Below is a list of all supported properties from all providers.

**Supported Item Properties**
- `name`: The filename without extension.
- `extension`, `ext`: The file extension.
- `filename`: The filename (`name`+`extension`).
- `directory`, `dir`: The directory path of the file.
- `value`, `path`, `filepath`: The raw item value (often the absolute filepath). 
- `initialvalue`, `ivalue`, `initialpath`, `ipath`, `initialfilepath`, `ifilepath`: The initial raw item value (readonly).
- `origin`: Set by the scan processor, indicating the input scan directory.
- `relpath`: The relative filepath, based on the `origin`.
- `size`, `filesize`: The filesize in bytes (supports unit conversion).
- `mime`: The mime type of the file (View [MimeTypesMap](https://github.com/hey-red/MimeTypesMap) for supported mime types).
- `md5`:  The MD5 hash of the file. 
- `sha256`: The SHA256 hash of the file.  
- `sha1`: The SHA1 hash of the file.
- `width`: The width of an image or video file in pixels.
- `height`: The height of an image or video file in pixels.
- `framerate`: The framerate of a video file in FPS.
- `duration`: The media duration, in milliseconds (supports unit conversion).
- `totalbitrate`: The total data rate in bits per second for all video and audio streams.
- `bitdepth`: The number of bits used in each pixel of the image (Typically 8, 16, 24, or 32)
- `megapixels`: The megapixels of the image/video file (Uses `width` and `height` properties).
- `pagecount`: The page count of the file.

### Global Properties
Global properties are persistent during the entire duration of the pipeline process execution. Meaning a global property created during the first processor can still be accessed by the last processor, and aren't dependent on the individual items.

Global properties are useful when working with aggregate processors like [[min|processors#min]], [[max|processors#max]], [[avg|processors#avg]] as they provide a means of accessing the single result from these processors within any other processor further down the line. 
