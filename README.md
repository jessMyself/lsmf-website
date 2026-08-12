# LSMF website

Public static website for the experimental Linux Security Management Framework.

The site uses semantic HTML5 and responsive CSS. It has no build-time
dependencies, runtime JavaScript, analytics, cookies, trackers, remote fonts,
or third-party page-load requests.

## Local preview

From this directory, run:

```sh
python3 -m http.server 8080
```

Then open <http://127.0.0.1:8080/>.

## Cloudflare Pages

- Production branch: `main`
- Framework preset: None
- Build command: blank, or `exit 0` if required
- Build output directory: `.`
- Root directory: blank
- Environment variables: none

Verify the generated `pages.dev` deployment before associating
`lsmf.jessiehink.ca` or changing DNS.

## Status

LSMF is experimental and is not production-ready. Live hardening and rollback
should be tested only in explicitly disposable systems.

## License

Website code and original vector assets are provided under the MIT License.
