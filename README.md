# acidcam-cli

Acidcam-CLI transforms videos into works of art, leveraging a vast array of filters to create unique visuals. This tool can be utilized either as a standalone application or in conjunction with other software to foster the creation of artistic images and videos. Designed for enthusiasts and Glitch artists alike, Acidcam-CLI serves as a creative catalyst.

System Requirements
For optimal performance and access to the full suite of filters, ensure your system has at least 8 GB of RAM.

Availability
Acidcam-CLI is available across multiple platforms including macOS, Linux, and Windows, catering to a wide audience of artists and developers.

Project Goals
This project aims to entertain and inspire, providing a foundation for Glitch artists and creative individuals to explore and expand their artistic expressions.

Filters
With over 1,000 filters to explore, Acidcam-CLI offers endless possibilities for artistic experimentation. These filters, or code snippets, manipulate images in various ways, allowing users to achieve distinctive and captivating results.

Installation and Use
For Linux/Unix with OpenCV:

To compile, first Install OpenCV if you are using debian you can do this with:

	$ sudo apt-get install libopencv-dev g++ cmake autoconf automake libtool git pkg-config 

Download libacidcam from: https://github.com/lostjared/libacidcam

Compile and install the library

    $ mkdir -p build && cd build
    $ cmake .. && make -j4 && sudo make install

If you are running on Linux you should use this command so it can find the library:

	$ sudo ldconfig

Then download this archive and enter the directory you extracted to in the terminal then:

    $ mkdir -p build && cd build
    $ cmake .. && make -j4 && sudo make install

** PYTHON SUPPORT STILL IN DEVELOPMENT **

If you wish to use Python scripts for filters:
First download and install Metacall http://github.com/metacall install
then configure and compile. You will also need to install the Metacall python module with pip3

    $ cmake .. -D ENABLE_METACALL=ON
    $ make -j4 && sudo make install

If are going to use acidcam with Metacall you need to set the shell envoriment variable LOADER_SCRIPT_PATH to the path with the python code you want to use an example:

	$ export LOADER_SCRIPT_PATH=/home/jared/scripts

Also set the library path for the metacall shared object files (.so)

	$ export PORT_LIBRARY_PATH=/usr/local/lib

After you do that if everything goes according to plan you can test it with:

	$ acidcam-cli -l

NOTE: Some of the filters that contain either a 720 or 1080 at the end require a lot of ram if you do not have enough the program will exit.

Video output uses the installed MXWrite library directly. Build MXWrite first,
then build acidcam-cli with CMake 3.20+ and a C++20 compiler. MXWrite's CMake
package supplies its FFmpeg, threading, and optional CUDA dependencies. Installs
under `/usr/local` are discovered automatically; for another prefix, pass
`-DCMAKE_PREFIX_PATH=/path/to/prefix` when configuring acidcam-cli.

The default encoder is `libx264` with CRF 24 and preset `medium`. Output frames
are queued with backpressure so encoding keeps every selected frame. OpenCV
still handles video input and filters. Output contains video only.

On Linux and macOS, press Ctrl+C (SIGINT) to stop processing after the current
frame and save the video written so far. SIGTERM and SIGHUP also request a
graceful stop. Allow the program to finish flushing queued frames and closing
the output file before opening it. SIGKILL cannot save or finalize the output.

```sh
acidcam-cli -i input.mov -o output.mp4 -f 1,2 --codec libx265 --crf 18 --preset slow
acidcam-cli -i input.mov -o output.mp4 -f 1 --codec h264_nvenc --cq 20 --preset p6
acidcam-cli -i input.mov -o output.mp4 -f 1 --codec libx264 --bitrate 8000000
acidcam-cli -i input.mov -o output.mp4 -f 1 --codec libx265 \
  --encoder-options '-tag:v hvc1 -pix_fmt yuv420p'
acidcam-cli --list-encoders
acidcam-cli --encoder-help h264_nvenc
```

`--codec` accepts `auto`, `software`, `nvenc`, or an exact encoder name reported
by `--list-encoders`. Hardware availability depends on the linked FFmpeg build,
drivers, and device. MXWrite's policy selections can fall back to software;
explicit encoder names follow MXWrite's encoder selection rules.

`--crf`, `--cq`, and `-Q` are aliases for the same integer quality setting
(0–51); MXWrite maps it to CQ for NVENC. Codec-specific quality ranges outside
this convenience setting can be supplied through `--encoder-options`.
`--bitrate` takes a positive integer in bits per second and disables built-in
CRF/CQ. `--preset` and `--tune` are encoder-specific. `--realtime` enables
MXWrite's low-latency defaults. `--encoder-options` accepts a quoted string of
FFmpeg-style **encoder** options, can be repeated, and overrides corresponding
built-in settings. It does not accept input/output filenames or general FFmpeg
filter and audio commands.

Legacy `-J x264`, `-J x265`, `-Q`, `-V` (H.264), and `-H` (HEVC) remain
available. `-J` also accepts exact encoder names; the old FourCC aliases `avc1`,
`hev1`, `hvc1`, `mp4v`, and `XVID` map to corresponding FFmpeg encoders. Arbitrary
OpenCV FourCC selection has been replaced by MXWrite encoder selection. The
separate archived `macos-static` and `windows` projects retain their old writer.

For the legacy Autotools build, explicitly supply `MXWRITE_CFLAGS` and
`MXWRITE_LIBS` from your MXWrite installation. Include FFmpeg flags and any
CUDA flags; `MXWRITE_HAS_CUDA_COPY` must match how MXWrite was built because it
affects the writer's class layout. CMake handles this automatically and is the
recommended build.

Remember to put quotes around arguments that use spaces for like file names etc..

 Command Line Arguments

	-l [List filters]

	-L [List Filters by Name]

	-i filename [input video]

	-o filename [output video]
	
	-a "filename1.mov, filename2.mov ..." [additional files to apply effect]

	-f 0,1,2 [filter list]

	-e flip input frame

	-v [show video while being processed]

	-c R,G,B [value RGB offsets]
	
	-p plugin.py [plugin written in Python see plugins folder]

	-x [list plugins in current directory (end with .py)]
	
	-n index [uses plugin index from list printed out with -x]

	-g filename [uses image file for blend with image filters]
	
	-b brightness [value from 0-255]

	-m gamma [value from 0-255]

	-s saturation [value from 0-255]

	-r color_map [value from 1-12]

	-k colorkey_image [filename for color keyed image (uses 255,0,255)]

	-S subfilter [subfilter used in some filters]

	-u Resolution to Resize ex 1920x1080 or 1280x720

	-F frame_rate force output frame rate

	-I frames skip any number of frames outputted to file

	-P path for metacall install location (usually /usr/local)

	-T thread count for Multithreaded filters (default is 4)

	-J x264 [encode H.264 through MXWrite]

	-J x265 [encode HEVC through MXWrite]

	-Q crf [CRF/CQ quality, 0-51]

	-j second layer video input



List of the Different Color maps you can apply with -r:

	1 Autum
	2 Bone
	3 Jet
	4 Winter
	5 Rainbow
	6 Ocean
	7 Summer
	8 Spring
	9 Cool
	10 HSV
	11 Pink
	12 Hot

	$ acidcam-cli -i test.mov -o output.mov -f 1,2 -k /path/to/colorkey.png

You can also apply a color key image 
all the pixels in the image that have the color value 255,0,255 will contain the filtered data rest of the pixels will be the same

Use a container supported by the selected encoder, such as .mp4, .mov, or .mkv.

Example:

	$ acidcam-cli -i input.mov -o output.mov -f 1,2,3

or resize video

	$ acidcam-cli -i input.mov -o output.mov -f 1,2,3 -u 1920x1080

use a subfiler give the index number followed by a colon and the subfilter it will use like this:
	
	$ acidcam-cli -i input.mov -o output.mov -f 962:3

to use a subfilter and other files use:

	$ acidcam-cli -i input.mov -o output.mov -f 962:0,10,5

or to view progress:

	$ acidcam-cli -i input.mov -o output.mov -f 0 -v

to list filters:

	$ acidcam-cli -l

to list plugins:

	$ acidcam-cli -x

to use plugin:

	$ acidcam-cli -i input.mov -o output.mov -p path/to/shared.acf -f plugin

or use:

	$ acidcam-cli -x

lists the plugins found then use -n index

	$ acidcam-cli -i input.mov -o output.mov -n 0 -f plugin

or add other filters:

	$ acidcam-cli -i input.mov -o output.mov -p path/to/shared.acf -f 0,plugin,1

or apply a color map:

	$ acidcam-cli -i input.mov -o output.mov -f 28,1 -r 3
	
or apply brightness/gamma/saturation

	$ acidcam-cli -i input.mov -o output.mov -b 100 -m 2 -s 25 -f 0,1


a example of using acidcam:

	$ acidcam-cli -i jaredoffice.mov -o blend.mov -g pencil.nin.png -f 31,168 -a "peace.1080p.mov, test.mov" -e -r 3 -c 0,0,50

another Example:

	$ acidcam-cli -i videofile.mov -o videooutput.mov -P /usr/local -n 0 -f plugin

