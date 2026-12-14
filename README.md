# lbs

[![Deploy to xmit](https://github.com/adamdjbrett/lbs/actions/workflows/xmit-deploy.yml/badge.svg?branch=main)](https://github.com/adamdjbrett/lbs/actions/workflows/xmit-deploy.yml)

### How to

Open `_data/metadata.yaml`

```
# SEO Configuration
title: Lyons Behavioral Services
description: Lyons Behavioral Services is now Lyons Psychological Services, PLLC
language: en
locale: en_US
image: /img/logofooter.avif
favicon: /img/logofooter.avif
url: http://localhost:8080


# Redirect Link URL
redirects:
  title: "Lyons Behavioral Services is now Lyons Psychological Services, PLLC"
  information: 
    text: "You will be automatically redirected to "
    site: "Lyons Psychological Services, PLLC"
    url: "https://www.adamdjbrett.com"
    second: 3
```

Change your redirects on `_data/metadata.yaml` , and update with your redirect url

Thanks to [xmit.co](https://xmit.co) for hosting.
