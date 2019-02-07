This week was held in Incheon, South Korea, the 104th MPEG meeting. For this occasion, the GPAC team worked hard to prepare the following contribution. \[textimport http://biblio.telecom-paristech.fr/cgi-bin/ws/biblio.cgi?type=standardisation&etat=submitted&id=13808\] This contribution discusses [SVC](https://gpac.wp.imt.fr/2013/04/26/mpeg-svc-in-gpac/ "MPEG-SVC in GPAC"), WebVTT and in particular the support for [MPEG-HEVC](http://en.wikipedia.org/wiki/High_Efficiency_Video_Coding) (High Efficiency Video Coding, a.k.a. H.265) packaging, streaming and playback in GPAC. I've extracted the HEVC related part of this contribution in this post. In the context of the [4Ever project](http://www.4ever-project.com/), support for [HEVC](http://www.ericsson.com/news/130424-next-generation-video-compression_244129228_c) has been added to GPAC according to the latest version of the latest HEVC specs and associated transport standards. **_Playback support_** The playback support is powered by the open-source [OpenHEVC decoder](https://github.com/OpenHEVC/openHEVC). HEVC support in GPAC should work on Windows and MacOSX (32 and 64 bits) starting with SVN revision 4524, and Linux and nightly builds should come soon. If you're interested in that part, you can also read the post: [Comparing HEVC and H.264 quality: see for yourself](http://vcodex.blogspot.co.uk/2013/04/comparing-hevc-and-h264-quality-using.html), by Iain Richardson. **_Multiplexing HEVC bitstreams into ISOBMF_** All profiles should be supported, interlace is not supported yet. The support is based on the study text of HEVC file format.

Operation

Command line example

Notes

HEVC Import

MP4Box -add file.hvc -new file.mp4

Adds file.hvc (Annex B format) to the given file.The default import format uses “hvc1” storage.

MP4Box -add file.bin:FMT=HEVC -new file.mp4

FMT is used to indicate the format is HEVC, and can be omitted if the file extension is hvc, hevc or 265

MP4Box -add file.hvc:fps=50 -new file.mp4

FPS is by default 25, and should be specified most of the time as VUI timing is not yet parsed.

HEVC File inspection

MP4Box -info file.mp4MP4Box -info ID file.mp4

Gives info on the file or on the track.

HEVC Export

MP4Box –raw <trackId> file.mp4

Exports an HEVC file to annex B format.

**_HEVC DASH_** All DASH operations from GPAC (client and MP4Box) are supported on HEVC, including bitstream switching modes using hev1. For more information on DASH, see [here](https://gpac.wp.imt.fr/player/features/dash/). **_MPEG-2 TS support_** All MPEG-2 TS operations from GPAC (client and MP42TS) are supported on HEVC. MP42TS can be used to generate TS files usable for DASH or for injection in modulation chains; it can also be used to send the TS over an UDP or RTP stream in unicast or multicast mode:

`./mp42ts -prog=hevc.mp4 -dst-file=test.ts`

Related links about GPAC and HEVC:

*   [Press Release for the NAB](http://broadcastengineering.com/ott/ateme-enables-open-source-implementation-supporting-hevc), by [Ateme](http://ateme.com/)