# Big Ben · The Artist’s Hand

**AWERE PICTURES** · A film by Robert Awere · V4 · 1:41

[Watch in The Screening Room](https://www.robertawere.com/films/#big-ben-v4) · [Programme and credits](https://github.com/robert-awere/video-film-sketch/blob/main/films/Big-Ben-V4.md)

These are the original 4K and 720p MP4s split at byte boundaries for Git storage. Both contain the full stereo soundtrack. The parts belong on this branch only. To reassemble the films from the root of this checkout on Linux or macOS, run

```sh
for size in 4K 720p; do
  file="Big-Ben-V4-Credited-$size.mp4"
  cat "editions/$file".part?? > "$file"
done
shasum -a 256 -c editions/SHA256SUMS.txt
```

Open the matching WebVTT file in `films/` for subtitles in English, French or Dutch.
