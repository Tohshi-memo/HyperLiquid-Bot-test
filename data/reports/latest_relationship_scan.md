# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T03:37:41.756310+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12094`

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

- `news_risk_high->unknown_24h` score `760.2588` n `74` status `ready` deltaP `2.4306` edge `63.3387` maxDD `0.0`
- `market_context_high->unknown_24h` score `334.6222` n `96` status `ready` deltaP `1.3889` edge `27.8803` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `216.7572` n `50` status `ready` deltaP `11.2805` edge `17.9879` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `216.7572` n `50` status `ready` deltaP `11.2805` edge `17.9879` maxDD `0.0`
- `market_context_high->unknown_4h` score `105.5314` n `176` status `ready` deltaP `6.1669` edge `8.7621` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `3.1058` n `74` status `ready` deltaP `-3.9569` edge `0.3128` maxDD `-1.2083`
- `market_context_high->equity_24h` score `2.628` n `96` status `ready` deltaP `19.0972` edge `0.3793` maxDD `-17.009`
- `news_risk_high->metal_4h` score `1.091` n `74` status `ready` deltaP `19.1002` edge `0.0068` maxDD `-0.4576`
- `market_context_high->index_24h` score `0.8355` n `96` status `ready` deltaP `25.1736` edge `0.0298` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `0.7852` n `74` status `ready` deltaP `22.0392` edge `-0.0404` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.6078` n `74` status `ready` deltaP `11.2599` edge `0.0014` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5166` n `74` status `ready` deltaP `14.9967` edge `0.001` maxDD `-0.3012`
- `risk_on_high->fx_4h` score `0.494` n `50` status `ready` deltaP `16.7805` edge `0.0049` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.494` n `50` status `ready` deltaP `16.7805` edge `0.0049` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1555` n `74` status `ready` deltaP `6.4695` edge `0.0004` maxDD `-0.221`
- `market_context_high->metal_24h` score `-0.0832` n `96` status `ready` deltaP `6.0764` edge `0.0332` maxDD `-3.4165`
- `market_context_high->index_1h` score `-0.1291` n `188` status `ready` deltaP `8.2112` edge `0.0003` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.1569` n `58` status `ready` deltaP `3.8974` edge `0.0013` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1569` n `58` status `ready` deltaP `3.8974` edge `0.0013` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2687` n `74` status `ready` deltaP `5.2517` edge `0.0291` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
