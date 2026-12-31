# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T12:07:32.707902+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12525`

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

- `news_risk_high->unknown_24h` score `413.2682` n `83` status `ready` deltaP `0.3472` edge `34.4367` maxDD `0.0`
- `risk_on_high->unknown_24h` score `412.5446` n `54` status `ready` deltaP `0.3472` edge `34.3764` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `412.5446` n `54` status `ready` deltaP `0.3472` edge `34.3764` maxDD `0.0`
- `market_context_high->unknown_24h` score `335.513` n `225` status `ready` deltaP `0.3472` edge `27.9571` maxDD `0.0`
- `risk_on_high->unknown_4h` score `168.6886` n `54` status `ready` deltaP `6.4024` edge `14.0147` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `168.6886` n `54` status `ready` deltaP `6.4024` edge `14.0147` maxDD `0.0`
- `market_context_high->unknown_4h` score `98.8386` n `235` status `ready` deltaP `2.1471` edge `8.2395` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `53.7074` n `83` status `ready` deltaP `-6.7022` edge `4.5479` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `18.0465` n `54` status `ready` deltaP `-5.9436` edge `1.5705` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `18.0465` n `54` status `ready` deltaP `-5.9436` edge `1.5705` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `11.1193` n `235` status `ready` deltaP `1.9366` edge `0.9407` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.8284` n `54` status `ready` deltaP `59.2013` edge `0.1043` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.8284` n `54` status `ready` deltaP `59.2013` edge `0.1043` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.8614` n `83` status `ready` deltaP `38.4622` edge `0.1898` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.5061` n `83` status `ready` deltaP `25.2866` edge `0.2528` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.3175` n `83` status `ready` deltaP `17.0222` edge `0.2855` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `1.2826` n `54` status `ready` deltaP `19.6928` edge `0.0117` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2826` n `54` status `ready` deltaP `19.6928` edge `0.0117` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7494` n `83` status `ready` deltaP `16.3147` edge `-0.0021` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6125` n `83` status `ready` deltaP `13.7129` edge `0.0107` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
