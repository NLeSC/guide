# Green Coding Tools

_Page maintainer: Carsten Schnober_ [@carschno](https://github.com/carschno)

Building and running computers consumes various resources that are finite and/or contribute to environmental damage and the human-made catastrophic climate change.
There are multiple initiatives to minimize that negative impact of software and hardware.

## Organizations

### [Green RSE SIG](https://socrse.github.io/green-sig/)

> [The] Green RSE special Interest Group (SIG) aims to build a supportive, collaborative community of research software engineers and researchers who code, to work together on understanding how to reduce the environmental impact of research software.

The [GREENER Principles for Sustainable Computing](https://socrse.github.io/green-sig/GREENER.html) by Loïc Lannelongue give guidelines to software developers and RSEs which points to consider from an environmental perspective

### [Green Software Foundation](https://greensoftware.foundation/)

> [The Green Software Foundation is] a nonprofit building the standards, tools, and community the tech industry needs to make software part of the climate solution — not the problem.

The organization develops [standards](https://greensoftware.foundation/standards/) for environmental impact metrics, [courses](https://greensoftware.foundation/education/) for building greener software, and [policy](https://greensoftware.foundation/policy/).

## Measuring Tools

### [EcoLogits](https://ecologits.ai/)

> EcoLogits is a suite of open source tools for estimating the environmental footprint of generative AI models at inference.

They provide a calculator that can be used through

- a [web interface](https://calculator.ecologits.ai/)
- a [Python library](https://ecologits.ai/latest/get_started/)
- a [TypeScript library](https://www.npmjs.com/package/@ecologits/ecologits.js)
- a [web API](https://api.ecologits.ai/docs)

The calculator estimates the consumption of energy, water, as well as carbon footprint, and metals & minerals use for based on calls to the largest commercial providers.

The libraries can be embedded into software which enables fine-grained analyses of impact of a software.
The web interface calculates the impact of typical tasks, like writing an email with AI, taking factors like location into account.

### [CodeCarbon](https://codecarbon.io/)

> Use CodeCarbon to track and reduce your CO₂ output from code running on your own hardware.

Where EcoLogits measures the impact of remote calls to AI providers, CodeCarbon does the same for self-hosted models.
Based on external parameters like the server type (cloud, local server, laptop, desktop) and location, it approximates electricity consumption and carbon fingerprint of a software.
