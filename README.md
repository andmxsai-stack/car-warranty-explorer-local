# Car Warranty Explorer

A static car comparison website with warranty, pricing, performance and specification information.

## Run locally

Extract the included car images from the repository root before opening the site.

```sh
tar -xzf car-images.tar.gz
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser. The extracted images are placed in `assets/cars/`. Image credits are included in the archive.

## Live site

https://andmxsai-stack.github.io/car-warranty-explorer-local/

GitHub Actions extracts the image archive and publishes the site to GitHub Pages on pushes to `main`.
