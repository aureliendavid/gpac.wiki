Introduction
============

MP4Box is a multimedia packager, with a vast number of functionalities: conversion, splitting, hinting, dumping and others. It is a command-line tool whose major switches are documented here.

This document may refer to IsoMedia files. IsoMedia is a generic name for all formats based on the MPEG-4 Part 12 specification: MP4, 3GP and MJ2K files. Support for MJ2K files has not be tested in GPAC yet.

As of version 0.2.4, MP4Box performs in-place rewrite of IsoMedia files (the input file is overwritten). You can change this behaviour by using the _\-out Filename_ option.

For older versions, when MP4Box is used to modify an existing IsoMedia file, the original file (for example _AFILE.mp4_) is NOT overwritten, the resulting file is stored in _out\_AFILE.mp4_. To specify another name for the resulting file, use the _\-out Filename_ option.

As of version 0.2.4, MP4Box always stores the file with 0.5 second interleaving and meta-data at the begining, making it suitable for HTTP streaming.

MP4Box usually generates a temporary file when creating a new IsoMedia file. The location of this temporary file is OS-dependent, and it may happen that the drive/partition the temporary file is created on has not enough space or no write access. In such a case, you can specify a temporary file location with the _\-tmp path\_to\_dir_ option.

**WARNING:** _MP4Box may create a file in this temporary directory, and then renamed it to the output name. If the final destination folder and the temporary folder are not on the same partition of the drive MP4Box will fail renaming the file. This applies to all edit operations using an existing input file and saving the result to this same file (not using -out switch to specify a different output filename) ._

MP4Box does NOT perform audio/video/image transcoding (re-encoding media tracks to a different coded format). If you need to transcode content, you will need other tools.

As of version 0.2.2, you don't need to follow any specific option ordering at prompt.

Please be aware that this page documents the latest version of MP4Box and may therefore give details on options available only on GPAC SVN. If your version of MP4Box does not support an option please upgrade.

MP4Box can be used to create MPEG-DASH content, as explained in [this post](https://gpac.wp.imt.fr/2012/02/01/dash-support/ "DASH Streaming Support").

General operations
==================

For more help, type _MP4Box -h general_

For more info on MP4Box and DASH, see [this post](https://gpac.wp.imt.fr/2012/02/01/dash-support/ "DASH Streaming Support").

Most of these options are used to specify how to store a given file, either just created/converted or existing.

**_\-tmp dir_**: specifies where the temporary file(s) used by MP4Box shall be created. This is quite useful on Windows systems where user may not has the rights to create temporary files. By default, MP4Box uses the OS temporary file handling as provided in C stdio.

**_\-inter Duration_** : interleaves media data in chunks of desired duration (in seconds). This is useful to optimize the file for HTTP/FTP streaming or reducing disk access. All meta data are placed first in the file, allowing a player to start playback while downloading the content. By default MP4Box always stores files with half a second interleaving and performs drift checking between tracks while interleaving. Specifying a 0 interleaving time will result in the file being stored without interleaving, with all meta-data placed at beginning of the file.

**_\-tight_** : performs sample-based interleaving of media tracks (!!the created file is much larger !!). This is normally used when hinting a file, in order to reduce disk seeks at server side (depending on server implementation).

**_\-flat_** : forces flat storage of the file: media data placed at the begining of the file without interleaving, and meta-data at the end of the file. When used with _\-add_ to create a new file, no temporary file is created (faster storage).

**_\-frag time\_ms_** : fragments the file with fragments of given duration. Movie fragmenting allows meta data (timing and co) to be interleaved with media data rather than at the begining or at the end of the file. Frgamenting a file will always disable interleaving.

**_\-out fileName_** : specifies to store the modified file to a different file, rather than overriding the input file.

**_\-new_** : forces creation of a new destination file. This is useful when importing media in batch processes for example. If not set and an existing file with the given name is found, all media import operations will be done on this file. This option is ignored when encoding scenes.

_**\-timescale VAL**_ : sets movie timescale to VAL ticks per second (default is 600).

**_\-no-sys_** : removes all MPEG-4 systems tracks and keeps an empty InitialObjectDescriptor will be left in the file for MPEG-4 Level@Profile indications.

**_\-no-iod_** : removes the file InitialObjectDescriptor.

**_\-isma_**: converts file to ISMA 1.0 specification. This is extremely useful since most MPEG-4 players only understand ISMA-like content. All systems information and tracks numbering are rewritten to comply to the specification. WARNING: some media tracks may be removed.

**_\-3gp_** : converts to 3GPP specification. This will remove all MPEG-4 Systems information, leaving only the audio/video/text media tracks supported by 3GPP. This option is always turned on when the file extension is '3gp' or '3g2'. WARNING: some media tracks may be removed.

**_\-brand ABCD\[:v\]_** : sets the major brand of a file. Brands are used to identify the most common usage of a file (MPEG-4 presentation, 3GP movie, etc...). If 'v' is set, also sets the version of the brand (default version is 0).

**_\-ab ABCD_** : adds an alternate brand to the file. Alternate Brands are used to identify the other possible usage of a file (whether the 3GP file compliant with MPEG-4, etc...)

**_\-rb ABCD_** : removes an alternate brand from the file.

**_\-rem trackID_** : removes given track from file.

**_\-rap trackID_** : removes all non-RAP samples from the track.

**_\-par trackID=PAR_** : sets pixel aspect ratio of given track. _PAR_ can be "none" to remove PAR info, or of the form "N:D" where N is PAR numerator and D its denominator. Only supported for MPEG-4 Visual and MPEG-4 AVC/H264

**_\-lang \[trackID=\]lang_** : sets the language of the given track or of all tracks if _trackID_ is not specified. The language can be either ISO 639-1 2-char code, ISO 639-2 3-char code, or the full language name. To get the listing of supported languages, use _MP4Box -languages_

**_\-delay trackID=TIME_** : sets track start-time offset, specified in milliseconds.

**_\-name trackID=NAME_** : sets track handler name. Handler name is sometimes used to identify the track content (for example, audio language).

**_\-cprt string_** : adds copyright to file.

**_\-keep-utc_ :** keeps UTC timing in the file after edit.

_**\-ref id:XXXX:refID**_ : adds a reference of type 4CC from track ID to track refID.

**_\-chap chap\_file_** : adds chapter information located in _chap\_file_ to the destination file. Chapter extensions have been introduced by Nero and are NOT standard extensions of IsoMedia file format, don't be surprised if some players don't understand them.

The following syntaxes are supported in the chapter text file, with one chapter entry per line:

*   _ZoomPlayer chapter files_ : **AddChapter(nb\_frames,chapter name)**,**AddChapterBySeconds(nb\_sec,chapter name)** and **AddChapterByTime(h,m,s,chapter name)**. One chapter entry per line.
*   _Time codes_ : **h:m:s name**, **h:m:s:ms name** and **h:m:s.ms name**. One chapter entry per line.
*   _SMPTE codes_ : **h:m:s;nb\_f/fps name** and **h:m:s;nb\_f name** with _nb\_f_ the number of frames and _fps_ the framerate. One chapter entry per line.
*   _Common syntax_ : **CHAPTERX=h:m:s\[:ms** or **.ms\]** on one line and**CHAPTERXNAME=name** on the other - the order is not important but chapter lines MUST be declared sequencially (same _X_ value expected for 2 consecutive lines).

**_\-udta ID:\[OPTS\]_**: sets UDTA box of track ID or of movie if ID is 0. Options are colon-separated:

*   type=CODE: code is the 4CC code of the UDTA (not needed for box= option)
*   box=FILE : FILE is the location of the udta data, formatted as serialized boxes
*   box=base64,DATA : DATA is the base64 encoded udta data, formatted as serialized boxes
*   src=FILE: FILE is the location of the udta data (will be stored in a single box of type CODE
*   src=base64,DATA : DATA is the base64 encoded udta data (will be stored in a single box of type CODE

If no source is set, UDTA of type CODE will be removed.

_**\-itags tag1\[:tag2\]**_ : sets iTunes tags to file. For supported tag lists; see MP4Box -tag-list.

Some existing MP4 files may use MPEG-4 Visual tracks with B-Frames in an improper way. There is currently no automatic cleaning of such files in MP4Box, but reimporting the track will solve the problem. To do this:

*   _MP4Box -avi trackID file.mp4_: exports track to avi (raw MPEG-4 video also possible).
*   _MP4Box -import file.avi dest.mp4_: converts avi into MP4 and handles B-Frame correct import (packed bitstreams, n-Vops).

File conversion
===============

For more help, type _MP4Box -h import_ MP4Box can convert the following files into compliant IsoMedia files:

*   RAW Formats and extensions:
    *   MPEG-4 Video (.cmp .m4v)
    *   MPEG-4 Audio ADTS-AAC (.aac) - ADIF or RAW formats not supported
    *   MPEG-1/2 Video (.m1v .m2v)
    *   MPEG-1/2 Audio (.mp3)
    *   JPEG and PNG Images (.jpg .jpeg .m4v)
    *   H263 Video (.263 .h263)
    *   AVC/H264 Video (.264 .h264, .26l .h26l)
    *   AMR and AMR-WideBand Speech (.amr .awb)
    *   EVRC Speech (.evc)
    *   SMV Speech (.smv)
    *   VobSub subtitles (.idx)
*   AV Containers and extensions:
    *   AVI (.avi) - Only MPEG-4 SP/ASP video and MP3 audio supported at the current time. To import AVC/H264 video, you must first extract the avi track with_MP4Box -aviraw video file.avi_.
    *   MPEG-TS (.m2t .ts) - Only MPEG-1/2 video and MPEG-1/2 audio supported at the current time.
    *   MPEG-PS (.mpg .mpeg .vob) - Only MPEG-1/2 video and MPEG-1/2 audio supported at the current time.
    *   QCP (.qcp)
    *   XIPH OGG (.ogg) - EXPERIMENTAL and not relevant to any IsoMedia-based standards. Only Vorbis audio and Theora video supported.
    *   NHNT (.media .info .nhnt) - for more info on this format, check the [NHNT documentation](http://gpac.sourceforge.net/doc_nhnt.php).
    *   NHML (.nhml) - for more info on this format, check the [NHML documentation](http://gpac.sourceforge.net/doc_nhnt.php#NHML).
    *   SAF (.saf) - SAF is the MPEG-4 LASeR transport format over http.
    *   IsoMedia files (no extension checking)
*   Text formats and extensions:
    *   SRT Subtitles (.srt)
    *   SUB Subtitles (.sub)
    *   QuickTime TeXML (.xml) - cf [QT documentation](http://developer.apple.com/documentation/QuickTime/QT6_3/index.html)
    *   [GPAC Timed Text](http://gpac.sourceforge.net/doc_ttxt.php) (.ttxt)

The conversion syntax is **MP4Box -add inputFile destinationFile**. This option is used to import media from several sources. You can specify up to 20 _\-add_ in common MP4Box builds. This process will create the destination file if not existing, and add the track(s) to it. If you wish to erase the destination file, just add the _\-new_ option.

Input file track selection
--------------------------

To select a desired media track, the following syntax is used:

*   _\-add inputFile#video_: adds the first video track in _inputFile_. DOES NOT WORK for IsoMedia nor MPEG-2 TS files.
*   _\-add inputFile#audio_: adds the first audio track in _inputFile_. DOES NOT WORK for IsoMedia nor MPEG-2 TS files.
*   _\-add inputFile#trackID=ID_ or _\-add inputFile#ID_: adds the specified track. For IsoMedia files, ID is the track ID. For other media files, ID is the value indicated by _MP4Box -info inputFile_.

MP4Box can import a desired amount of the input file rather than the whole file. To do this, use the syntax _\-add inputFile%N_, where N is the number of seconds you wish to import from input. MP4Box cannot start importing from a random point in the input, it always import from the begining.

When using _\-add_ option, MP4Box will automatically create default BIFS and OD tracks to make the resulting file compliant with the ISMA 1.0 standard if possible. If the destination file extension is .3gp or .3g2, MP4Box will automatically make the file 3GP(2) compliant. This means that MP4Box will always remove any systems tracks when using _\-add_, you may prevent this by using the _\-keepsys_ option. If the destination file extension is .m4a, MP4Box will automatically setup the proper informations needed by iTunes.

When using _\-add_ option to import an existing IsoMedia file, MP4Box will automatically **REMOVE ALL TRACKS** not complying to the MPEG-4 or 3GPP(2) specifications. If you want to keep such tracks, use the _\-keepall_ option.

_Note on text import_ : When importing SRT or SUB files, MP4Box will choose default layout options to make the subtitle appear at the bottom of the video. You SHOULD NOT import such files before any video track is added to the destination file, otherwise the results will likelly not be useful (default SRT/SUB importing uses default serif font, fontSize 18 and display size 400x60). For more details on 3GPP timed text, please [go here](http://gpac.sourceforge.net/doc_ttxt.php).

Import Options
--------------

There are several media-specific options which can be used when importing media. To know which options are supported for non-IsoMedia files, use the _\-info_ option for the desired media track, for example _MP4Box -info 2 file.mpg_.

**_\-dref_** : MP4Box can import media data without copying it, this is called _data referencing_. The resulting file only contains the meta-data of the presentation (frame sizes, timing, etc...) and references media data in the original file. This is extremely useful when developping content, since importing and storage of the MP4 file is much faster and the resulting file much smaller. Use the _\-dref_ option to enable data referencing.

_Note_ : Data referencing may fail on some files because it requires the framed data (eg an IsoMedia sample) to be continuous in the original file, which is not always the case depending on the original interleaving or bitstream format.

**_\-sbr_** : forces importing the AAC-ADTS file as AAC SBR (aka HE-AAC, aka aacPlus) with backward compatible signaling (eg non SBR aware decoders should play the file).

**_\-sbrx_** : forces importing the AAC-ADTS file as AAC SBR (aka HE-AAC, aka aacPlus) with non-backward compatible signaling (eg non SBR aware decoders should NOT play the file).

**\-ovsbr** : oversample SBR. _Note_: SBR AAC, PS AAC and oversampled SBR cannot be detected at import time.

_**\-ps**_ : forces importing the AAC-ADTS file as backward compatible signaling of AAC-PS.

_**\-psx**_ : forces importing the AAC-ADTS file as non-backward compatible signaling of AAC-PS

_Note_ : MP4Box cannot detect whether AAC input is regular or SBR AAC, so you must use one fo these options if you want to import AAC SBR files.

**_\-nodrop_** : Some AVI files may have non-coded frames (n-VOPs) introduced by the encoder. By default, MP4Box will discard these frames, hence producing a variable frame-rate visual stream. You can force MP4Box to keep constant frame-rate by specifying _\-nodrop_ while importing the AVI file.

**_\-packed_**: When importing raw MPEG-4 Video, forces considering the bitstream as the dump of an AVI Packed Bitstream (removes all n-vops and import as constant FPS).

**_\-fps FrameRate_** : If possible, will override the original video frame rate. This option is also used when importing SUB text files to specify the SUB framerate. _Framerate_ is a double-precision number.

**_\-mpeg4_** : This option forces MPEG-4 stream descriptions for formats having several description syntax available (QCELP, EVRC and SMV audio).

**_\-agg N_** : Aggregates N audio frames in an IsoMedia sample. This option is only valid for some 3GP(2) audio formats (AMR, QCELP, EVRC and SMV audio). The maximum acceptable value is 15.

When importing several tracks/sources in one pass, all options will be applied if relevant to each source. These options are set for all imported streams. If you need to specify these options par stream, the syntax is: **MP4Box -add stream\[:opt1:...:optN\] dest.mp4**

The following options are available:

*   _dur=_ specifies amount of media to be imported, in seconds.
*   _lang=language_ specifies the frame rate for the imported media.
*   _delay=delta_ specifies the imported media initial delay in ms.
*   _par=A:B_ specifies the Pixel Aspect Ratio to assign to the imported media, or "none".
*   _name=Val_ specifies the name to give to the media track.
*   _ext=EXT_ overrides file extension when importing.
*   _hdlr=code_ sets track handler type to the given code point (4CC).
*   _disable_ imported track(s) will be disabled
*   _group=G_ adds the track as part of the G alternate group. If G is 0, the first available GroupID will be picked.
*   _fps=N_ same as -fps.
*   _agg=val_ same as -agg.
*   _dref_ same as -dref.
*   _nodrop_ same as -nodrop.
*   _packed_ same as -packed.
*   _sbr_ same as -sbr.
*   _sbrx_ same as -sbrx.
*   _ps_ same as -ps option.
*   _psx_ same as -psx option.
*   _ovsbr_ same as -ovsbr option
*   _mpeg4_ same as -mpeg4 option
*   _svc_ import SVC with explicit signaling (no AVC base compatibility)
*   _nosvc_ discard SVC data when importing
*   _subsamples_ adds SubSample information for AVC+SVC
*   _font_ specifies font name for text import (default "Serif")
*   _size=s_ specifies font size for text import (default 18)
*   _stype=4CC_ forces the sample description type to a different value. **!! THIS MAY BREAK THE FILE WRITING !!**
*   _chap_ specifies the track is a chapter track. If not set, the track will be a caption track.
*   chapter="Some Name": sets a unique nero-style chapter for this file, starting at 0.
*   chapfile="Some Name": same as -chap
*   _layout=WxHxXxY_ specifies the track layout - if W (resp H) = 0, the max width (resp height) of the tracks in the file are used. - if Y=-1, the layout is moved to the bottom of the track area - X and Y can be omitted (:layout=WxH)

_Note on OGG Support_ : MP4Box can import OGG files containing either Vorbis audio or Theora video. This feature is experimental and support for these media formats in IsoMedia files is NOT STANDARDIZED anywhere. This should only be used for development and R&D purposes, and you must be aware that files created this way may be unusable, even with future versions of GPAC.

File Splitting and Concatenation
================================

For more help, type _MP4Box -h general_

MP4Box can split IsoMedia files by size, duration or extract a given part of the file to new IsoMedia file(s). This process requires that at most one track in the input file has non random-access points (typically one video track at most). This process will also ignore all MPEG-4 Systems tracks and hint tracks, but will try to split private media tracks.

*   _Note 1_ : The input file must have enough random access points in order to be splitted. This may not be the case with some video files where only the very first sample of the video track is a key frame (many 3GP files with H263 video are recorded that way). In order to split such files you will have to use a real video editor and re-encode the content.
*   _Note 2_ : You can add media to a file and split it in the same pass. In this case, the destination file (the one which would be obtained without spliting) will not be stored.

**_\-split time\_in\_seconds_** : splits the input file in a sequence of files lasting at most the specified time. Depending on random access distribution in the file (sync samples), the duration of the resulting files may be less than specified.

**_\-splits size\_in\_kb_** : splits the input file in a sequence of files of maximum specified size. Depending on random access distribution in the file (sync samples), the size of the resulting files may be less than specified.

**_\-splitx StartTime:EndTime_** : extracts a subfile from the input file. _StartTime_ and _EndTime_ are specified in seconds. Depending on random access distribution in the file (sync samples), the startTime will be adjusted to the previous random access time in the file.

**_\-splitz StartTime:EndTime_** : extracts a subfile from the input file. _StartTime_ and _EndTime_ are specified in seconds. Depending on random access distribution in the file (sync samples), the startTime will be adjusted to the previous random access time in the file, and the endTime will be adjusted to the last sample before the last RAP in the extracted chunk.

**_\-cat a\_file_** : concatenates _a\_file_ to input file (samples are added to existing tracks rather than added to new tracks). The usage is the same as _\-add_, you may use non IsoMedia input files (for example, AVIs or MPEGs) and concatenates them directly into a new IsoMedia file. This process will remove all MPEG-4 systems tracks from the final file and make it compliant to ISMA or 3GP just like the _\-add_ process. You can instruct MP4Box not to remove MPEG-4 systems tracks by specifying _\-keepsys_. You can also specify multiple source for a single cat operation, i.e. combining multiple -add and one -cat, by using the following syntax:

_MP4Box -cat FILE1+FILE2+FILE3 -cat FILE4... out.mp4_

where FILE follows the -add syntax, including all possible options.

File hinting
============

For more help, type _MP4Box -h hint_

IsoMedia File Hinting consists in creating special tracks in the file that contain transport protocol specific information and optionally multiplexing information. These tracks are then used by the server to create the actual packets being sent over the network, in other words they provide the server 'hints' regarding packet building, hence their names: Hint Tracks.

MP4Box can generate these hint tracks for the RTP protocol (the most widely used protocol for multimedia streaming). The resulting file can then be streamed to clients with any streaming server understanding the IsoMedia file format and hint tracks, such as Apple's QTSS/DSS servers.

**_\-hint_** : hints the given file for RTP/RTSP

**_\-mtu size_** : specifies the desired maximum packet size, or MTU (Maximum Transmission Unit). This must be choosen carefully: specifying too large packets will result in undesired packet fragmentation at lower transport layers. The default size when hinting is 1450 bytes (including the 12 bytes RTP header).

**_\-multi \[maxptime\]_** : enables sample concatenation in a single RTP packet for payload formats supporting it. _maxptime_ is an optional integer specifying the maximum packet duration in milliseconds, used for some audio payloads. Its default value is 100 ms.

**_\-copy_** : forces hinted data to be copied to the hint track. This speeds up packet building at server side but takes much more space on disk.

**_\-rate clock\_rate_** : specifies the rtp clock rate in Hz when no default one exists for the given RTP payload. The default rate of most AV formats is 90000 Hz or the audio sample rate.

**_\-mpeg4_** : forces usage of MPEG-4 Generic Payload whenever possible.

**_\-latm_** : forces usage of LATM payload for MPEG-4 AAC.

**_\-static_** : enables usage of static RTP payload IDs (pre-defined IDs as specified in RTP). By default MP4Box always uses dynamic payload IDs, since some players do not recognize static ones.

**_\-sdp\_ex string_** : adds the given text to the movie SDP information (_\-sdp\_ex "a=x-test: an sdp test"_) or to a track (_\-sdp\_ex "N:a=x-test"_, where N is the hint track or its base track ID). This will take care of SDP line ordering. WARNING: You cannot add anything to SDP, please refer to[RFC2327](http://www.faqs.org/rfcs/rfc2327.html) for more info.

**_\-unhint_** : removes all hint tracks and SDP information from file. This can be useful since MP4Box doesn't remove any existing hint tracks when hinting the file.

For advanced users, MP4Box can allow you to specify special options of the MPEG-4 Generic RTP payload format:

**_\-ocr_** : forces all media tracks in the file to be served synchronized. This is needed because most streaming servers don't support desynchronized tracks in a single file. Be extremelly carefull when designing MPEG-4 interactive presentations for streaming since you will have to take care of the streaming server capabilities... MP4Box generates warnings when the file timeline can be ambiguously interpreted by the server.

**_\-iod_** : prevents ISMA-like IOD generation in SDP. MP4Box automatically detects ambiguous (ISMA/non-ISMA) files but nobody's perfect. This shouldn't be used with -isma option.

**_\-rap_** : signals random access points in the payload.

**_\-ts_** : signals AU timestamps in the payload. This option is automatically turned on when B-Frames (or similar) are detected in the media.

**_\-size_** : signals AU size in the payload.

**_\-idx_** : signals AU sequence number in the payload.

MP4Box always detects the best payload possible and when not found gets back to MPEG-4 Generic payload. The configuration of the MPEG-4 Generic payload is quite complex, so MP4Box always computes the most suitable configuration for you.

_Examples:_

*   _Prepare any mp4 for ISMA streaming_: MP4Box -isma -hint myfile.mp4
*   _Prepare an mp4 optimized for server_: MP4Box -hint -copy -tight myfile.mp4
*   _Prepare a complex mp4 with BIFS for streaming_: MP4Box -ocr -iod -hint myfile.mp4
*   _Prepare any 3GP/MP4 for safe streaming_: MP4Box -nosys -hint myfile.3gp

_Q&As:_

### _Can I stream MP4 files created with MPEG4IP's mp4creator to GPAC?_

It depends. mp4creator hints mp3 audio with MPA or MPA-robust payload formats, specific to mp3 streams. MPA-robust is not supported in GPAC and is not on the list of priorities, we strongly prefer working with RFC3640 payload for MPEG-4 streams. However if no MPA-robust payload is used, both players and hinters should interoperate.

### _Can I stream MP4 files created with MP4Box to MPEG4IP player?_

It depends. MPEG4IP works with ISMA / plain AV files, therefore you should first convert your file to ISMA before hinting.

### _Can I stream complex MPEG-4 presentations created with MP4Box to any player ???_

Yes and no. GPAC uses RFC3640 to stream MPEG-4 systems information, and most players don't accept that (they usually use their own format). Moreover RTSP servers as known today only understand simple synchronized presentations, and most MPEG-4 presentations have too complex timing for servers to handle. If you need to know more about that join us in our forums.

File Dumping and information
============================

For more help, type _MP4Box -h dump_ MP4Box has many dump functionalities, from simple track listing to more complete reporting of special tracks

**_\-info_** : prints some file information. File can be an IsoMedia file or any file supported by MP4Box for import.

**_\-info TrackID_** : prints extended track information for IsoMedia files, and supported import flags for other files.

**_\-std_** : dumps to stdout instead of file.

**_\-diso_** : creates XML dump of the file structure.

**_\-drtp_** : creates XML dump of all hint tracks samples of a hinted mp4 file.

**_\-dcr_** : creates XML dump of all ISMACryp tracks.

**_\-dts_** : dumps DTS (decoding timestamp) and CTS (composition timestamp) of all tracks, reporting found errors.

**_\-sdp_** : creates SDP file associated with a hinted mp4 file.

**_\-ttxt_** : converts input subtitle (SRT, SUB) to GPAC TTXT format.

**_\-ttxt TrackID_** : dumps text track to TTXT XML format.

**_\-srt_** : converts input subtitle (TTXT, SUB) to SRT format.

**_\-srt TrackID_** : dumps text track to SRT format.

Media track Extraction
======================

For more help, type _MP4Box -h extract_ MP4Box can extract media tracks in a variety of formats:

**_\-raw TrackID_** : extracts track to its native format.

**_\-raws TrackID_** : extracts each track sample to a file. To extract a single sample, use _\-raws TrackID:N_

**_\-avi TrackID_** : extracts visual track in avi format (MPEG-4 Visual and AVC/H264 supported).

**_\-nhnt TrackID_** : extracts track in [NHNT format](http://gpac.sourceforge.net/doc_nhnt.php).

**_\-nhml TrackID_** : extracts track in [NHML format](http://gpac.sourceforge.net/doc_nhnt.php#nhml).

**_\-qcp TrackID_** : same as _\-raw_ but defaults to QCP file for EVRC/SMV.

**_\-aviraw track_** : extracts avi track to its native format. _track_ can be one of _video, audio, audioN_ N being the number of the audio track.

**_\-single TrackID_** : extracts track in a new MP4 with a single track.

**_\-saf_** : remux input file to a SAF multiplex. This can also be used directly when encoding a LASeR content.

Scene Description Coding
========================

For more help, type _MP4Box -h dump_ and __MP4Box -h encode__ MP4Box can be used to encode and decode MPEG-4 Scene Description. It may also be used to convert to and from the various textual format: BT, XMT-A, WRL (VRML97), X3D in XML or VRML format, LASeR and SVG. These conversions will not always work since these standards do not use the same set of nodes.

**_\-mp4_** : specifies input file is to be encoded. Supports .bt (BT), .xmt (XMT-A), .wrl (VRML97), .swf (Flash) and SVG/LASeR (.svg or .xsr) input. For more details on flash input, try _MP4Box -h swf_. For more details on BT/XMT-A, [go here](http://gpac.sourceforge.net/doc_bt.php).

**_\-def_** : encodes nodes and routes names, rather than just binary identifiers. This is useful when developping content otherwise the decoded scene becomes quickly messy.

**_\-log_** : generates log file for BIFS encoder and for LASeR encoder/decoder. The log is only useful to debug the scene codecs.

**_\-ms_** : specifies the media source to check for track importing. This is needed when no MuxInfo is present in the BT file, although this is not recommended. By default, MP4Box looks for tracks in MYFILE.mp4 when encoding MYFILE.bt

**_\-bt_** : dumps scene in a BT file.

**_\-xmt_** : dumps scene in an XMT-A file.

**_\-wrl_** : dumps scene into VRML97 format - unknown/incompatible nodes are removed.

**_\-x3d_** : dumps scene into X3D/XML format - unknown/incompatible nodes are removed.

**_\-x3dv_** : dumps scene into X3D/text format - - unknown/incompatible nodes are removed.

**_\-lsr_** : dumps scene in a LASeR+XML file.

**_\-svg_** : dumps LASeR scene root node to an SVG file.

_Note_ : conversion from VRML-based scene graphs to/from SVG-based scene graphs is not supported.

LASeR encoding options
----------------------

**_\-resolution res_** : specifies the resolution to use when encoding points. Value ranges from -8 to 7, and all coordinates are multiplied by 2^res. The default resolution used is 0.

**_\-coord-bits bits_** : Number of bits used to encode a point coordinate. Default value is 12 bits.

**_\-scale-bits bits_** : Number of extra bits used to encode a scale factor (scale factor are therefore encoded on coord\_bits+scale\_bits). Default value is 0 bits.

**_\-auto-quant res_** : resolution is given as if using _\-resolution_ but coord-bits and scale-bits are computed dynamically. The default resolution used is 0.

Scene Random Access
-------------------

MP4Box can encode BIFS or LASeR streams and insert random access points at a given frequency. This is useful when packaging content for broadcast, where users will not turn in the scene at the same time. In MPEG-4 terminology, this is called the scene carousel.

**_\-carousel time_** : inserts random access points at the desired frequency, specified in milliseconds. This cannot be used with the _\-sync or -shadow_ option.

**_\-shadow time_** : inserts random access points at the desired frequency, specified in milliseconds. This cannot be used with the _\-sync or -carousel_ option. The difference with _\-carousel_ is that random access samples can only be inserted as a substitution to existing samples, therefore their frequency is not guaranteed.

**_\-sync time_** : forces sync sample at the desired frequency by replacing the original sample. Time is specified in milliseconds. This cannot be used with the _\-shadow or -carousel_ option.

Encryption
==========

For more help, type _MP4Box -h crypt_ MP4Box supports ISMA E&A specification, better known as ISMACryp. In order to describe the cryptographic info, GPAC uses its own XML format documented [here](http://gpac.sourceforge.net/doc_ismacryp.php)

**_\-crypt drm\_file_** : encrypts IsoMedia file according to rules specified _drm\_file_.

**_\-decrypt drm\_file_** : decrypts IsoMedia file. _drm\_file_ is optional if the keys are stored within the file.

**_\-set-kms \[trackID=\]kms\_uri_** : changes the URI of the key management system for the specified track, or for all tracks in the file if no trackID is given.

Metadata Packaging
==================

For more help, type _MP4Box -h meta_ IsoMedia files can be used as generic meta-data containers, for examples storing XML information and sample images for a movie. These information can be stored at the file root level, as is the case for MPEG-21 file format, or at the moovie or track level for a regular movie.

**_\-set-meta args_** : assign the given type to the meta container (similar to file branding). Arguments syntax is _ABCD\[:tk=ID\]_ where:

*   _ABCD_ : four char meta type (NULL or 0 to remove meta)
*   _tk=ID_ : if not set, use the root (file) meta is used. If ID is 0, the moovie (moov) meta is used, otherwise the given track meta is used

**_\-add-item args_** : adds a file resource to the meta container. Arguments syntax is _file\_path + options (':' separated)_ with the following options:

*   _tk=ID_ : meta adressing (file, moov, track) - same as above.
*   _name=str_ : overrides the item name, otherwise the file name is used.
*   _mime=mtype_ : specifies the item mime type.
*   _encoding=enctype_ : specifies the item content-encoding type.

_Note_ : a file\_path of **this** or **self** means the item is the containing file itself.

**_\-rem-item args_** : removes the given resource from the meta container. Arguments syntax is_item\_ID\[:tk=ID\]_.

**_\-set-primary args_** : sets the given item as primary item for the meta container. A primary item is the item used when no XML information is available in the meta container. Arguments syntax is _item\_ID\[:tk=ID\]_.

**_\-set-xml args_** : sets XML data of the meta container. Arguments syntax is_xml\_file\_path\[:tk=ID\]\[:binary\]_, where binary specifies that the XML is not in plain text.

**_\-rem-xml \[tk=ID\]_** : removes XML data from the meta container.

**_\-dump-xml args_** : dumps XML data of the meta container to a file. Arguments syntax is_output\_file\_path\[:tk=ID\]_.

**_\-dump-item args_** : dumps given item to file. Arguments syntax is_item\_ID\[:tk=ID\]\[:path=fileName\]_, where path is the output file name.

**_\-package_** : packages the input XML file into an ISO container. All local media referenced (except hyperlinks) are added to file (only 'href' and 'url' attributes are currently processsed).**THIS IS AN EXPERIMENTAL FEATURE NOT FULLY TESTED**

Misc
====

For more help, type _MP4Box -h_

**_\-nodes_** : prints list of MPEG-4 nodes supported in this MP4Box build.

**_\-node NodeName_** : prints MPEG-4 node syntax: fields, their type, event type, default value and quantization info if any. Note this works only for nodes supported in the current built.

**_\-xnodes_** : prints list of X3D nodes supported in this MP4Box build.

**_\-xnode NodeName_** : prints X3D node syntax: fields, their type, event type and default value. Note this works only for nodes supported in the current built.

**_\-snode NodeName_** : prints possible attributes and properties of the SVG node. Note this works only for nodes supported in the current built.

**_\-languages_** : prints list of supported languages and their ISO 639 associated codes.

**_\-hash_** : generates SHA-1 Hash of the input file.

**_\-bin_** : converts input XML file using [NHML bitstream syntax](https://gpac.wp.imt.fr/mp4box/media-import/nhml-format/#NHMLBS "NHML Format") to binary.