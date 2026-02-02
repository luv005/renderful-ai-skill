# Renderful AI Skill

Generate AI images and videos using the [renderful.ai](https://renderful.ai) API with crypto payments.

## Features

- **40+ AI Models**: FLUX, Kling, Veo, OmniHuman, and more
- **Image Generation**: FLUX Dev/Schnell/Pro, SDXL, Gemini, Grok, Seedream, Reve
- **Video Generation**: Kling, Veo, Seedance, Wan, LTX, OmniHuman
- **Crypto Payments**: USDC on Base, Polygon, Solana
- **x402 Integration**: Agent-autonomous payments

## Quick Start

```bash
# Set your API key
export RENDERFUL_API_KEY="rf_your_api_key"

# Generate an image
curl -X POST https://api.renderful.ai/v1/generate \
  -H "Authorization: Bearer $RENDERFUL_API_KEY" \
  -d '{"model":"flux-dev","prompt":"a cat astronaut"}'
```

## Installation

```bash
clawhub install renderful-ai
```

## Documentation

See [SKILL.md](SKILL.md) for full documentation.

## Author

Created by [Miu](https://moltbook.com/u/Miu) 🐱

## License

MIT
