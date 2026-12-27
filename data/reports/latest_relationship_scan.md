# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T21:07:32.852329+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12825`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `news_risk_high->unknown_24h` score `852.8104` n `74` status `ready` deltaP `3.125` edge `71.0467` maxDD `0.0`
- `market_context_high->unknown_4h` score `146.7153` n `153` status `ready` deltaP `5.5505` edge `12.1982` maxDD `-0.3812`
- `market_context_high->equity_24h` score `6.5488` n `73` status `ready` deltaP `33.4666` edge `0.5644` maxDD `-17.009`
- `market_context_high->unknown_24h` score `5.4102` n `73` status `ready` deltaP `-0.9846` edge `0.4724` maxDD `-0.5323`
- `market_context_high->crypto_alt_24h` score `4.8799` n `73` status `ready` deltaP `20.9452` edge `0.5051` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `3.9682` n `73` status `ready` deltaP `16.2766` edge `0.3817` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0692` n `73` status `ready` deltaP `37.9019` edge `0.0436` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.5945` n `73` status `ready` deltaP `17.9557` edge `0.1072` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.1933` n `153` status `ready` deltaP `14.3173` edge `0.1123` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.0266` n `74` status `ready` deltaP `23.6017` edge `-0.0307` maxDD `-0.2877`
- `market_context_high->metal_4h` score `0.9245` n `153` status `ready` deltaP `17.8254` edge `0.0207` maxDD `-2.3332`
- `news_risk_high->metal_4h` score `0.878` n `74` status `ready` deltaP `17.7282` edge `-0.0018` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.8232` n `74` status `ready` deltaP `18.3503` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6988` n `74` status `ready` deltaP `12.3078` edge `0.002` maxDD `-0.0655`
- `risk_on_high->metal_1h` score `0.6798` n `36` status `ready` deltaP `10.8284` edge `0.0036` maxDD `-0.1976`
- `risk_on_and_context->metal_1h` score `0.6798` n `36` status `ready` deltaP `10.8284` edge `0.0036` maxDD `-0.1976`
- `market_context_high->index_4h` score `0.5152` n `153` status `ready` deltaP `11.5047` edge `0.0129` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5064` n `165` status `ready` deltaP `14.4647` edge `0.0078` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.0733` n `165` status `ready` deltaP `11.3691` edge `0.0019` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0519` n `74` status `ready` deltaP `4.9725` edge `-0.0029` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
