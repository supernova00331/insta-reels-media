# insta-reels-media

`insta-reels-auto` 파이프라인이 만든 인스타그램 릴스 mp4를 공개 HTTPS 주소로 서빙하는 저장소입니다.

- 공개 주소: `https://supernova00331.github.io/insta-reels-media/reels/<주제ID>-<UTC시각>.mp4`
- 업로드는 `insta-reels-auto` GitHub Actions의 `공개 미디어 저장소 업로드` 단계가 수행합니다.
- 오래된 영상은 자동 정리됩니다(7일 초과 또는 최근 10개 초과분 삭제).
- 이 저장소는 인스타그램 Graph API의 `video_url`(Meta 서버가 직접 내려받는 공개 주소) 용도입니다.
