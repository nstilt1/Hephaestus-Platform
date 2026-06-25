# ABC Serverless Site

https://alteredbrainchemistry.com

## Features

* Serverless:
  * extremely low cost (mostly free tier).
  * high availability.
  * automatic scaling.
  * zero servers to manage.
* Integrates with Software Licensor licensing API out of the box.
* Rust Lambda backend. High performance.
  * Fast cold starts and minimal resource usage.
  * Compiled for `aarch64`, targetting the Graviton 2 processor for extra optimizations.
* Bun package manager and runtime for the NextJS frontend.
* CMS editor for making new pages without writing any code.
  * Can add pages to:
    * `/blog`
    * `/downloads`
    * `/shop`
    * `/webapps`
  * Theoretically, we could add pages to root (`/`) but they would need to be added to some sort of navigation menu or page somewhere.
* Automated Publishing Pipeline. GitHub Actions pipeline with IAM role integration. No more:
  * manual uploads, 
  * manual signing, 
  * or manual version updates in the frontend.
* Media upload admin page for adding thumbnails, images, downloads, and other content to the CDN via a presign API endpoint.
* Licenses page so users can view their licenses, activated machines, and license expirations.
* Custom animations:
  * WebGPU/WASM/Rust-powered kaleidoscope animation with controls.
  * CSS animation (my "Daydream Filter" effect)