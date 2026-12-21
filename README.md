# Birthday Wishes

A heartfelt, mobile-friendly interactive birthday greeting with layered CSS scenes, music, swipe/keyboard navigation, and personalised links.

## Personalize a link

Use `to` for the recipient and `from` for the sender:

`https://pixel0play-priyanshu.github.io/birthday-wishes/?to=Alex&from=Priyanshu`

The `sender` parameter is also supported as an alias for `from`:

`https://pixel0play-priyanshu.github.io/birthday-wishes/?to=Alex&sender=Priyanshu`

## Add the song

Upload your song to the repository root with this exact filename:

`Birthday.mp3`

The page references `Birthday.mp3` directly and handles a missing file gracefully until it is added. Browsers may block audible autoplay until the visitor interacts; the music button and first gesture retry playback.

## Publish with GitHub Pages

This repository includes a GitHub Pages workflow. In **Settings → Pages**, choose **GitHub Actions** as the source if Pages is not already enabled. Pushes to `main` deploy the site.
