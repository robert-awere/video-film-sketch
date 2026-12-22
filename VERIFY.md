# Download and verify the films

[Programme](README.md) · [Release](https://github.com/robert-awere/video-film-sketch/releases)

For a single film, choose a viewing copy or master in the [programme](README.md). To verify the entire collection, use the GitHub CLI for the releases and curl for the films delivered by the AWERE PICTURES media host. Allow at least 5 GB.

```sh
mkdir -p screenings
gh release download v1.0.0 --repo robert-awere/video-film-sketch --pattern '*.mp4' --dir screenings
gh release download v1.1.0 --repo robert-awere/video-film-sketch --pattern 'UAE-*' --dir screenings
gh release download v1.2.0 --repo robert-awere/video-film-sketch --pattern '*.mp4' --dir screenings
gh release download v1.3.0 --repo robert-awere/video-film-sketch --pattern '*.mp4' --dir screenings
gh release download v1.4.0 --repo robert-awere/video-film-sketch --dir screenings
gh release download v1.5.0 --repo robert-awere/video-film-sketch --dir screenings
curl -fL 'https://d2ol7oe51mr4n9.cloudfront.net/user_3DzQnERc8SaC1asLQkyPFnipUMq/c44d4376-d2dd-412d-9000-02adcce1548f.mp4' -o screenings/Seven-Milliseconds-720p.mp4
curl -fL 'https://d2ol7oe51mr4n9.cloudfront.net/user_3DzQnERc8SaC1asLQkyPFnipUMq/e149fff2-d2ce-4fac-99d4-3733d6452d88.mp4' -o screenings/Opus-5.6-Directors-Cut-4K.mp4
curl -fL 'https://d2ol7oe51mr4n9.cloudfront.net/user_3DzQnERc8SaC1asLQkyPFnipUMq/8c004885-6f59-41fe-8b2f-d38d72d231cc.mp4' -o screenings/Opus-5.6-Directors-Cut-Mobile.mp4
```

From a clone of this repository, with the downloads in `screenings/`, run the matching command. Every line should end in `OK`.

```sh
# Linux
(cd screenings && sha256sum --check ../SHA256SUMS.txt)
# macOS
(cd screenings && shasum -a 256 -c ../SHA256SUMS.txt)
```

The [inventory](catalogue.json) gives exact byte sizes, durations, frame counts, codecs and SHA-256 values measured before upload. The 2 Director’s Cut files were downloaded again and verified against the approved masters. Container duration can differ slightly from picture duration because of audio padding.

To use a separate text track, download it from the film notes. Open the MP4 in a player such as VLC, then select the subtitle file. Several films already include visible text. The Smaller Giant has a descriptive WebVTT track. Birds Eye-View has no associated text track.
