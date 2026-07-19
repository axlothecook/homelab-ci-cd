# Homelab CI/CD
All my self-hosted projects deploy to my Raspberry Pi the same way, so instead of explaining the pipeline in every repo, it is written here once.

## The pipeline
I made a diagram of the whole flow. A push to main kicks off GitHub Actions: tests run first, then the app is built into an arm64 Docker image and pushed to GHCR, then CI connects to the Pi over Tailscale and the Pi pulls the new image and restarts its stack. If a test fails, nothing gets deployed.

![images](https://github.com/user-attachments/assets/0ff14368-6e20-42be-98d8-5ad120e8d583)

## How does GitHub Container Registry (GHCR) work here?
After pushing to main branch, GitHub Actions builds the app into a Docker image. Then CI logs into ghcr.io, tags the image and pushes it as a package stored under my GitHub account, from which the Pi pulls via docker compose pull and runs it. 

Basically the image is built in GitHub's cloud and the Pi just downloads the finished result. GHCR only receives and stores it.

### Why not build on Pi?
Building the image on Pi would be slow and heavy for the small machine. That's why a registry and CI are used. Any registry could have been used - Docker Hub, GHCR, etc.

## How it evolved
The pipeline was built three times, once per project, and each pass added something.

### Version 1
The first version was established in May 2026 through [Game Shop](https://github.com/axlothecook/gameshop), an ecommerce demo. The CI built the arm64 image and pushed it to GHCR. A week later the deploy job followed, which included Tailscale, SSH to the Pi, pull and restart. Its backend workflow actually still stops at publishing, it pushes the image without deploying it.

### Version 2
The second version was a result of deploying a [resume creating project](https://github.com/axlothecook/Create_Resume-umbrella) in June of the same year. It started with the full pipeline from version 1 and added the same-origin feature: the frontend calls the API on its own origin under /api prefix, because the earlier setup with a separate api subdomain made the login cookie cross-site and browsers dropped it.

### Version 3 (current one)
The third major upgrade came with the deployment of my biggest project - [the archery club project](https://github.com/axlothecook/Archery-club-umbrella) - over two months (June and July 2026). It is the newest and the most complete version: every repo runs its tests in CI before anything gets built, the Pi prunes old images after each deploy so the disk does not fill up, and the admin dashboard redeploys only its own container instead of restarting the whole stack.
