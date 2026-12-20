# Download and verify the films

[Programme](README.md) · [Release](https://github.com/robert-awere/video-film-sketch/releases)

For a single film, choose its mobile or master link in the programme. For the entire collection, the [GitHub CLI](https://cli.github.com/) can download all 27 MP4s and the UAE production files into an empty directory. Allow at least 4 GB.

```sh
gh release download v1.0.0 --repo robert-awere/video-film-sketch --pattern '*.mp4' --dir screenings
gh release download v1.1.0 --repo robert-awere/video-film-sketch --pattern 'UAE-*' --dir screenings
gh release download v1.2.0 --repo robert-awere/video-film-sketch --pattern '*.mp4' --dir screenings
gh release download v1.3.0 --repo robert-awere/video-film-sketch --pattern '*.mp4' --dir screenings
```

From a clone of this repository, with the downloads in `screenings/`, run the matching command. Every line should end in `OK`.

```sh
# Linux
(cd screenings && sha256sum --check ../SHA256SUMS.txt)
# macOS
(cd screenings && shasum -a 256 -c ../SHA256SUMS.txt)
```

The [inventory](catalogue.json) gives exact byte sizes, durations, frame counts, codecs and SHA-256 values measured before upload. All 27 video exports decoded through FFmpeg with error checking enabled. Container duration can differ slightly from picture duration because of audio padding.

To use a separate text track, download it from the film notes. Open the MP4 in a player such as VLC, then select the subtitle file. Several films already include visible text. The Smaller Giant has a descriptive WebVTT track. Birds Eye-View has no associated text track.
