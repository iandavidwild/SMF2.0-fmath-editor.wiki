# Prerequisites

Ensure you have [SMF2.0-fmath-mod](https://github.com/iandavidwild/SMF2.0-fmath-mod) installed in your forum. You can do this simply using the Package Manager for your site. Once installed, a new 'fMath' button will be added to the text editor

[![f_Math_editor_button.png](https://s6.postimg.cc/vcl8ihjch/f_Math_editor_button.png)](https://postimg.cc/image/3p8j4dy5p/)

Clicking on the fMath button will display a Temporary Window if the fMath editor has not been installed on your server:

[![temporary_editor_popup.png](https://s6.postimg.cc/8b4ncqrep/temporary_editor_popup.png)](https://postimg.cc/image/54a3t46yl/)

In this guide we will show you how to install the Editor so that clicking on the fMath button will display the fMath editor:

# Getting the files onto your server

1. Download the fMath editor (either as a ZIP or TAR.GZ bundle) from this project's [Releases page](https://github.com/iandavidwild/SMF2.0-fmath-editor/releases). Be sure to download the latest release.
2. Upload the editor ZIP or TAR.GZ bundle to your server using the FTP/SFTP client of your choice.
3. You need to ensure you expand the files into the correct location on your server. In the directory on your server from which your forum is served you will find a directory called 'fmath':

[![fmath_folder_location.png](https://s6.postimg.cc/6jboi3v9t/fmath_folder_location.png)](https://postimg.cc/image/z8ykeqz9p/)

4. Change directory into the _fmath_ folder. See that it contains only two files:

[![two_files_in_fmath.png](https://s6.postimg.cc/hiwvtt8v5/two_files_in_fmath.png)](https://postimg.cc/image/dzay40659/)

6. Remove these two files and expand the ZIP/TAR.GZ bundle into this folder. NOTE that the bundle may contain another folder with the same name as the ZIP/TAR.GZ file, which in turn contains the editor files. You will need to ensure that the editor files are in the _fmath_ folder and not in a subfolder:

[![fmath_editor_in_place.png](https://s6.postimg.cc/3qigxoxdt/fmath_editor_in_place.png)](https://postimg.cc/image/vqmkhz0u5/)

7. Finally, remember to change ownership of the fMath editor files so that your web server can actually serve them.

# Testing the Installation

Once all the files are in place, add or edit a post and press the fMath button again. Now the editor should now be displayed in the popup:

[![fmath_editor_working.png](https://s6.postimg.cc/ke9z0b2gx/fmath_editor_working.png)](https://postimg.cc/image/agyy78uv1/)

# Troubleshooting
If the editor doesn't appear then check the following:
1. Have you copied the fMath editor files to the correct place on your server?
2. Do the fMath files and folders on your server have the correct permissions?




