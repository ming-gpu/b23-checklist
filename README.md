# B23 Checklist

Static interactive B23 checklist page. No build step, no external assets, and progress is stored in the browser with `localStorage`.

## Live

https://ming-gpu.github.io/b23-checklist/

## Run locally

Open `index.html` directly, or serve the folder:

```sh
python3 -m http.server 4173
# then open http://127.0.0.1:4173/
```

## Source

Originally served on the LAN by the `b23-checklist-web-1` nginx container at `http://127.0.0.1:18094/`, proxied by Caddy at `https://b23.lan.ming.ovh`.
