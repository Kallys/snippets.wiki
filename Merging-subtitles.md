## Description
php/MergeSubs.php is a script allowing you to merge multiple srt files with a video file into a single MKV container.

This script will search for every srt files in same folder as video, starting with same name, using language suffix as defined in ISO639-2 or ISO639-1, preceding by a dot.
Example : 
* my_movie.avi
* my_movie.eng.srt <= English subtitle
* my_movie.is.srt <= Icelandic subtitle
* my_movie.srt <= Default subtitle (french)

## Additional requirements
* isutf8
* iconv
* mkvmerge

## Installation
`# ln -s /path/to/MergeSubs.php /usr/local/bin/mergesubs`

̀`# chmod a+rx /usr/local/bin/mergesubs`

## Example
In terminal, type : 

`$ mergesubs /path/to/my/movies/movie.mp4`

Or also : 

`$ find /path/to/my/movies -type f -iname "*.mp4" -exec mergesubs {} \;`