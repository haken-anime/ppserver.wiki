# API 仕様
- [メディアリスト](メディアリスト)

## API v1
V1では1server 1Api
[sample api](http://haken-anime.org/apps/ppserver/demo)

```json
[
  {
    "url": "http://haken-anime.org/apps/ppserver/demo/assets/sample_movie.mp4",
    "title": "PPServer Sample"
  }
]
```

###Movie File Field

|clumn|require|format|example|
|-----|-------|----|-------|
|url|require|url|http://haken-anime.org/apps/ppserver/demo/assets/sample_movie.mp4|
|title|require|string|PPServer Sample|
|subtitle|optional|string|Subtitle|
|chapter|optional|string|chapter|
|category|optional|string|アニメ|
|recorded_at|optional|ISO8601|2015-03-08T17:30:00+09:00|
|thumbnail_url|optional|url|http://haken-anime.org/apps/ppserver/demo/assets/sample_movie.png|