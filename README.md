# HSC Signatures — Art in Motion (recovery in progress)

**This is an incomplete recovery, not a finished backup.** The Art in Motion page and all five image assets are available on this branch. The complete cinematic entrance video has not been restored yet. The main branch still contains the older Wear It Loud design.

## For Claude

Use this branch to review the blue Art in Motion page, its product front/back controls, artwork variants, artist story and Powered by SiteStyles footer. The root index.html is the newer design. Its media references have been changed from embedded data to local assets/ paths so the code is readable.

The page expects assets/entrance.mp4. That file is currently missing. Twelve of sixteen video transfer pieces are preserved here as assets/entrance.mp4.part-000 through part-011; pieces 012 through 015 are still missing. Do not substitute an unrelated video or describe this backup as complete.

The source computer disconnected during the transfer. The complete original site is saved separately as HSC Signatures — Art in Motion, version 2, source commit 9642a81dce1ea1b228d4d56b5d2e7103a8ac1f45. Original preview: https://hsc-signatures.halliboo-castleberry.chatgpt.site (owner sign-in may be required).

## Finish and verify

Restore the original 1,887,479-byte entrance.mp4 from the saved source. Its SHA-256 must be:

77b6dc609f24a1b530ce8ca1b8ef9f1a13cedada8144df1d96c301ec1bab966a

After restoring the video, serve this folder with python3 -m http.server 8000 and verify playback, sound/replay controls, front/back views, and all three artwork variants before moving the complete version to main.

This remains a collection preview; final sizes, pricing and checkout are not connected. The original portrait-on-front / blue signatures.-on-back arrangement is preserved. The later portrait-on-back direction is pending.
