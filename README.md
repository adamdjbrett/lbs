# lbs

[![Deploy to xmit](https://github.com/adamdjbrett/lbs/actions/workflows/xmit-deploy.yml/badge.svg?branch=main)](https://github.com/adamdjbrett/lbs/actions/workflows/xmit-deploy.yml)

## Lyons domain redirect

The [full site](https://lyonsbehavioralservices.com/) is published from
[lyons-1](https://github.com/adamdjbrett/lyons-1). Edit content there.

This repository publishes only the permanent redirect for
`www.lyonspsychologicalservices.com` to xmit. The workflow checks the
destination homepage and privacy page before deploying `.github/xmit.toml`.
Cloudflare handles the public aliases and preserves path and query.
The Eleventy files are a fallback for the previous hosting provider.

Thanks to [xmit.co](https://xmit.co) for hosting.
