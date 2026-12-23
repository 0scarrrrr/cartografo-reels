# cartografo-reels

The MP4 files of the Cartógrafo reels (cartografo.app). **Never commit MP4s here**: each batch is a GitHub Release (`lote-YYYY-MM-DD`) with the videos as assets, named `<day>-<format>-<subject>.mp4`.

- The recipe of each video (format, subject, wording, engine, music) lives in the site's source repo, under `reels/`. A video can always be drawn again from it.
- The queue (`public/reels/queue.json` in the source repo) names the release (`release`) of every video that lives here. The Worker serves `https://cartografo.app/reels/<file>` by reading the asset from the release, so Instagram, Facebook and TikTok still fetch it from the site's own address.
- Public on purpose: the Worker reads the assets without a token, and every video is public once published.
