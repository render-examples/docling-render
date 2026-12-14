# Docling on Render

Deploy [Docling Serve](https://github.com/docling-project/docling-serve) to Render with one click. Docling converts PDFs, Office documents, HTML, and images to Markdown, JSON, HTML, and more. It runs layout analysis, table structure recognition, and OCR, so it keeps tables, headings, and reading order intact.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/render-examples/docling-render)

## What gets deployed

| Service | Type | Plan | Purpose |
| --- | --- | --- | --- |
| `docling` | Web service (prebuilt image) | Pro | REST API, async task API, and web UI at `/ui` |

The service runs the official CPU-only image, `quay.io/docling-project/docling-serve-cpu`, with the default models baked in. It has no database or disk.

## Deploy

1. Click **Deploy to Render**, then **Deploy Blueprint**. There's nothing to fill in.
2. The first deploy pulls a 4.4 GB image, so it takes a few minutes.
3. When the service is live, copy the generated `DOCLING_SERVE_API_KEY` from its **Environment** tab. Every request needs it in the `X-Api-Key` header.

## Use the web UI

Open `https://<your-service>.onrender.com/ui` and enter the API key when asked. You can upload files or paste URLs, choose options, and preview or download the results.

## Use the REST API

Convert a file:

```sh
curl -X POST https://<your-service>.onrender.com/v1/convert/file \
  -H "X-Api-Key: $DOCLING_SERVE_API_KEY" \
  -F "files=@report.pdf"
```

Or a URL:

```sh
curl -X POST https://<your-service>.onrender.com/v1/convert/source \
  -H "X-Api-Key: $DOCLING_SERVE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sources": [{"kind": "http", "url": "https://arxiv.org/pdf/2408.09869"}]}'
```

The Markdown is in `document.md_content`. To get other formats, add `to_formats`, such as `-F "to_formats=json"` or `"options": {"to_formats": ["md", "json"]}`. The interactive API reference is at `/docs`, and the [upstream usage guide](https://github.com/docling-project/docling-serve/blob/main/docs/usage.md) lists every option.

### Long documents: use the async API

Synchronous requests wait at most 2 minutes. On this plan a 9-page PDF with tables takes about a minute, so send longer documents to the async endpoints:

```sh
# Start the task
curl -X POST https://<your-service>.onrender.com/v1/convert/file/async \
  -H "X-Api-Key: $DOCLING_SERVE_API_KEY" -F "files=@book.pdf"
# => {"task_id": "...", "task_status": "pending", ...}

# Poll until task_status is "success"
curl https://<your-service>.onrender.com/v1/status/poll/<task_id> \
  -H "X-Api-Key: $DOCLING_SERVE_API_KEY"

# Fetch the result
curl https://<your-service>.onrender.com/v1/result/<task_id> \
  -H "X-Api-Key: $DOCLING_SERVE_API_KEY"
```

Results are kept in memory. Each one is deleted 5 minutes after you first fetch it, and all of them are lost when the service restarts or redeploys.

## Customize

The template sets these in [`render.yaml`](render.yaml). Change them in the service's **Environment** tab:

- `DOCLING_SERVE_MAX_FILE_SIZE` (default `52428800`, 50 MB): the largest file accepted, in bytes.
- `DOCLING_SERVE_MAX_NUM_PAGES` (default `300`): the most pages converted per document.
- `DOCLING_SERVE_ENG_LOC_NUM_WORKERS` (default `1`): how many conversions run at once. Each one adds memory, so raise the plan before raising this.

All of Docling Serve's settings are listed in its [configuration docs](https://github.com/docling-project/docling-serve/blob/main/docs/configuration.md).

## How it works

The Blueprint runs the upstream image unchanged and sets these defaults for a public endpoint:

- **Authentication:** Render generates `DOCLING_SERVE_API_KEY`, and every API route requires it. `/health`, `/ready`, the UI's static files, and the API reference are public.
- **Callbacks off:** callbacks make the server POST results to any URL, including private addresses on your Render private network, so `DOCLING_SERVE_ENABLE_CALLBACKS` is `false`.
- **Public addresses only for URL sources:** Docling refuses to fetch private, loopback, and link-local addresses. It checks every connection and redirect, so hostnames that resolve to private addresses are also refused. This protection is built into Docling. The template doesn't add it.
- **Limits:** upstream has no file size or page limits by default. The template caps both.
- **One server process:** Uvicorn otherwise starts one process per CPU, and each keeps its own task list and its own copy of the models. Async result requests would then hit the wrong process about half the time and return 404, and memory use would double. `UVICORN_WORKERS=1` prevents both.

**Why the Pro plan:** the service uses about 1.4 GB at idle, with the models loaded, and more than 2 GB while converting. Standard's 2 GB isn't enough. For faster or parallel conversions, choose a larger plan and raise `DOCLING_SERVE_ENG_LOC_NUM_WORKERS`.

## Upgrade

Change the image tag in [`render.yaml`](render.yaml) to a newer [release](https://github.com/docling-project/docling-serve/releases), then commit. The Blueprint redeploys the service.

## Notes

- Conversion runs on CPU. Render doesn't offer GPUs, so vision-language model pipelines (such as `vlm` with SmolDocling) are slow here.
- Remote services (sending pictures to an external API for descriptions) and external plugins are off, as in upstream's defaults.
- Upstream also offers an RQ engine with Redis for running workers on several machines. This template uses the simpler local engine.

## License

This template is MIT licensed. Docling Serve and Docling are [MIT licensed](https://github.com/docling-project/docling-serve/blob/main/LICENSE).
