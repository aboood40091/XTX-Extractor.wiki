# Welcome to the XTX Extractor wiki!
This wiki shows documentations of the Tegra X1 Texture (.xtx) file format.  
This format was originally called NTX, but they changed it throughout the time.
  
# File Header
The file header consists of 10 bytes:  
_______________________________________________________________________________________________  
Offset: 0x00  
Size: 4  
Description: Magic number, always <tt>0x4E 0x76 0x46 0x44</tt> (NvFD)  
_______________________________________________________________________________________________  
Offset: 0x04  
Size: 4  
Description: Size of header in bytes, always <tt>0x10</tt>  
_______________________________________________________________________________________________  
Offset: 0x08  
Size: 4  
Description: Major version number, always <tt>0x01</tt>  
_______________________________________________________________________________________________  
Offset: 0x0C  
Size: 4  
Description: Minor version number, always <tt>0x01</tt>  
_______________________________________________________________________________________________  
  
# Block Header
The block header directly follows the file header:  
_______________________________________________________________________________________________  
Offset: 0x00  
Size: 4  
Description: Magic number for block headers, always <tt>0x4E 0x76 0x42 0x48</tt> (NvBH)  
_______________________________________________________________________________________________  
Offset: 0x04  
Size: 4  
Description: Size of block header in bytes, always <tt>0x24</tt>  
_______________________________________________________________________________________________  
Offset: 0x08  
Size: 8  
Description: Size of following data in bytes  
_______________________________________________________________________________________________  
Offset: 0x10  
Size: 8  
Description: Offset to data, relative to start of the block header  
_______________________________________________________________________________________________  
Offset: 0x18  
Size: 4  
Description: Block type  
_______________________________________________________________________________________________  
Offset: 0x1C  
Size: 4  
Description: Global Block Index  
_______________________________________________________________________________________________  
Offset: 0x20  
Size: 4  
Description: Increasing Block Type Index  
_______________________________________________________________________________________________  
  
# Texture info
The texture info directly follows the block header that has a block type <tt>0x02</tt>:  
_______________________________________________________________________________________________  
Offset: 0x00  
Type: u64  
Size: 8 bytes  
Description: Data Size  
_______________________________________________________________________________________________  
Offset: 0x08  
Type: u32  
Size: 4 bytes  
Description: Alignment  
_______________________________________________________________________________________________  
Offset: 0x0C  
Type: u32  
Size: 4 bytes  
Description: Width  
_______________________________________________________________________________________________  
Offset: 0x10  
Type: u32  
Size: 4 bytes  
Description: Height  
_______________________________________________________________________________________________  
Offset: 0x14  
Type: u32  
Size: 4 bytes  
Description: Depth  
_______________________________________________________________________________________________  
Offset: 0x18  
Type: u32  
Size: 4 bytes  
Description: Target  
_______________________________________________________________________________________________  
Offset: 0x1C  
Type: u32  
Size: 4 bytes  
Description: Format  
_______________________________________________________________________________________________  
Offset: 0x20  
Type: u32  
Size: 4 bytes  
Description: Number of Mipmaps  
_______________________________________________________________________________________________  
Offset: 0x24  
Type: u32  
Size: 4 bytes  
Description: Sub Image Pitch  
_______________________________________________________________________________________________  
Offset: 0x28  
Type: u32 * 16  
Size: 64 bytes  
Description: Mipmap offsets: relative to the start of the mipmap data  
_______________________________________________________________________________________________  
Offset: 0x68  
Type: NVNpackagedTextureLayout  
Size: 8 bytes  
Description: Layout  
_______________________________________________________________________________________________  
Offset: 0x70  
Type: NVNboolean  
Size: 1 byte  
Description: Sparse  
_______________________________________________________________________________________________  
  
# Image data
The (swizzled) image data directly follows the block header that has a block type <tt>0x03</tt>  
  
# Image mipmaps
The (swizzled) image mipmap data directly follows the (swizzled) image data  
  
# Image Formats
WIP, coming soon.