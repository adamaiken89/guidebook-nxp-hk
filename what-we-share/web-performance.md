# Introduction to web performance <!-- omit in toc -->

Table of contents

- [How slow is slow?](#how-slow-is-slow)
- [Tool](#tool)
- [How to make it faster](#how-to-make-it-faster)
- [Modern web application architecture](#modern-web-application-architecture)
- [1. Cache assets as much as possible](#1-cache-assets-as-much-as-possible)
  - [Cache on browsers](#cache-on-browsers)
  - [Cache on servers](#cache-on-servers)
- [2. Compression](#2-compression)
- [3. Reduce overhead on browsers](#3-reduce-overhead-on-browsers)
  - [Consider HTTP3](#consider-http3)
  - [Avoid generating CORS](#avoid-generating-cors)
- [Recommended readings](#recommended-readings)

## How slow is slow?

[Core Web Vitals](https://web.dev/articles/vitals)

- FCP (First Contentful Paint) – Respond quickly
- LCP (Largest Contentful Paint) – Get to the point
- CLS (Cumulative Layout Shift) – Don’t move stuff
- FID (First Input Delay) – Don’t load too much

## Tool

[Lighthouse](https://developer.chrome.com/docs/lighthouse/overview) – A built-in tool in Google Chrome that reports Core Web Vitals and suggests improvements

## How to make it faster

1. Reduce requests to servers
2. Reduce size of each request
3. Make requests as early as possible
4. Make requests as much as possible concurrently
5. Make the web server faster

## Modern web application architecture

A modern web application often has three main parts:

- **Single-page application** (public and static)
- **API** (authenticated and dynamic)
- **Downloadable content** (authenticated but static)

## 1. Cache assets as much as possible

### Cache on browsers

Caution: It does not work for the first time load

1a. What can be cached

- HTML file
- JavaScript files
- CSS files
- AOB - images, fonts, robot.txt, favicon

1b. Add HTTP headers to the web server

- `Cache-Control "private, max-age=31536000"` (local cache)
- `Cache-Control "public, max-age=31536000"` (shared cache)

2a. What cannot be cached

- API response JSON
- Uploaded documents

2b. To secure private content, consider

- `Cache-Control "no-store, no-cache, must-revalidate, proxy-revalidate"`

### Cache on servers

- Consider caching API responses
- This can be hard with RPC-style design
- With REST and stateless APIs, the cache key can be defined easily (e.g. by resource URL)

## 2. Compression

- Text files
  - The web server can compress data before sending
  - Common types: gzip, br (Brotli), deflate
  - Brotli generally gives the best compression
  - Very effective for text (JSON, JS, CSS, HTML, etc.)
  - Node.js – [compression](https://github.com/expressjs/compression)
  - nginx – `default.conf`

    ```bash
    server {
        listen {{ .Values.service.port }};
        root /usr/share/nginx/html;

        gzip on;
        gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript image/svg+xml image/x-icon;

        ...
    }
    ```

- Multimedia files

  - Choose a good format
    - For `jpeg`, `jpg`, `gif`, `png` – consider `webp`; see [Squoosh](https://squoosh.app) by Google
    - For `svg` – optimize with [SVGO](https://github.com/svg/svgo)
    - For automation, consider the Vite [image optimizer plugin](https://github.com/FatehAK/vite-plugin-image-optimizer)

## 3. Reduce overhead on browsers

### Consider [HTTP3](https://www.cloudflare.com/learning/performance/what-is-http3)

- Make sure your web content supports at least HTTP2, upgrade your infrastructure to support HTTP3
- [How to check which protocol I am using?](https://stackoverflow.com/questions/78246219/azure-application-gateway-http-2-not-working)

### Avoid generating [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)

- Calling other origins triggers extra preflight requests
- Consider a proxy so the browser makes requests to the same domain as the site

## Recommended readings

- [Tips to improve website speed | How to speed up websites](https://www.cloudflare.com/learning/performance/speed-up-a-website)
- [Website Load Time & Speed Statistics: Is Your Site Fast Enough?](https://wp-rocket.me/blog/website-load-time-speed-statistics)
- [NGINX Performance Tuning Tips and Optimization Strategies](https://www.cloudpanel.io/blog/nginx-performance)
