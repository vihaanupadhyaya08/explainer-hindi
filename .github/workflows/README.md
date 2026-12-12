name: Daily Hindi YouTube Short

on:
  schedule:
    - cron: "30 13 * * *"   # main run   (13:30 UTC = 7:00 PM IST)
    - cron: "30 17 * * *"   # safety-net retry (11:00 PM IST); does nothing if today's video already went out
  workflow_dispatch:
    inputs:
      topic:
        description: "Topic (leave blank to auto-pick)"
        required: false
        default: ""
      dry_run:
        description: "Dry run: build the video but do NOT upload to YouTube"
        type: boolean
        default: true

permissions:
  contents: write   # lets the run commit data/history.json (also keeps the schedule alive)

concurrency:
  group: shorts
  cancel-in-progress: false

jobs:
  make-short:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4

      - name: Unpack code (self-contained, nothing else to upload)
        run: |
          mkdir -p data
          [ -f data/history.json ] || echo '{"videos": []}' > data/history.json
          base64 -d <<'B64_END' | tar xz
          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
          B64_END

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip

      - name: Install ffmpeg and fonts
        run: |
          sudo apt-get update -qq
          sudo apt-get install -y -qq ffmpeg fonts-dejavu-core fonts-noto-core
          fc-list | grep -i "Noto Sans Devanagari" | head -2 || echo "WARNING: Devanagari font missing"

      - name: Install Python packages
        run: pip install -r requirements.txt

      - name: Create and upload the Short
        env:
          # ---- secrets (Settings > Secrets and variables > Actions > Secrets) ----
          GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
          PEXELS_API_KEY: ${{ secrets.PEXELS_API_KEY }}
          YT_CLIENT_ID: ${{ secrets.YT_CLIENT_ID }}
          YT_CLIENT_SECRET: ${{ secrets.YT_CLIENT_SECRET }}
          YT_REFRESH_TOKEN: ${{ secrets.YT_REFRESH_TOKEN }}
          GROQ_API_KEY: ${{ secrets.GROQ_API_KEY }}            # optional backup LLM
          POLLINATIONS_API_KEY: ${{ secrets.POLLINATIONS_API_KEY }}  # optional, removes AI-image throttling
          PIXABAY_API_KEY: ${{ secrets.PIXABAY_API_KEY }}            # optional free stock photos
          # ---- optional variables (Settings > Secrets and variables > Actions > Variables) ----
          NICHE: ${{ vars.NICHE || 'amazing science, space, history, human body, nature and India facts explained simply for Hindi-speaking viewers' }}
          LANGUAGE: ${{ vars.LANGUAGE || 'Hindi' }}
          TREND_GEO: ${{ vars.TREND_GEO || 'IN' }}
          TTS_VOICE: ${{ vars.TTS_VOICE || 'hi-IN-MadhurNeural' }}
          GTTS_LANG: hi
          CAPTION_UPPERCASE: "false"
          TTS_RATE: ${{ vars.TTS_RATE || '+3%' }}
          PRIVACY_STATUS: ${{ vars.PRIVACY_STATUS }}
          VIDEOS_PER_DAY: ${{ vars.VIDEOS_PER_DAY }}
          YT_CATEGORY_ID: ${{ vars.YT_CATEGORY_ID }}
          GEMINI_MODELS: ${{ vars.GEMINI_MODELS }}
          AI_DISCLOSURE: ${{ vars.AI_DISCLOSURE || 'स्क्रिप्ट और आवाज़ AI टूल्स की मदद से बनाई गई है।' }}
          FONT_NAME: ${{ vars.FONT_NAME || 'Noto Sans Devanagari' }}
          SYNTHETIC_MEDIA: ${{ vars.SYNTHETIC_MEDIA }}
          VISUAL_STYLE: ${{ vars.VISUAL_STYLE }}
          IMAGE_MODEL: ${{ vars.IMAGE_MODEL }}
          # ---- manual-run inputs (passed via env, never interpolated into the shell) ----
          TOPIC: ${{ github.event.inputs.topic }}
          DRY_RUN: ${{ github.event.inputs.dry_run == 'true' }}
        run: python -m autopilot.main

      - name: Save history (so topics never repeat)
        if: always()
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add data/history.json
          if git diff --cached --quiet; then
            echo "No history change."
          else
            git commit -m "chore: record published short"
            for i in 1 2 3; do
              git pull --rebase --autostash origin "$GITHUB_REF_NAME" && git push && break || sleep 5
            done
          fi

      - name: Keep the video as a downloadable artifact
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: short-video
          path: out/
          retention-days: 14
          if-no-files-found: ignore
